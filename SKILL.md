---
name: fusion360-addin
description: Fusion 360 add-in development guide — architecture, API gotchas, preview transactions, units, components, sketches, features, CAM, and persistence
triggers:
  - user
  - model
---

# Fusion 360 add-in development guide

A distillation of hard-won lessons from real add-in projects and Autodesk sample
code. Use this as a checklist when designing or debugging a Fusion add-in.
The highest-risk areas are preview transactions, assembly-context entity proxies,
sketch coordinate spaces, units/expression semantics, and asynchronous batch/CAM
operations; start there when debugging.

## 1. Recommended architecture

- **Separate model building from command UI.**
  - Keep a pure `build(design, values, ...)` function that owns all geometry.
    Both an MCP automation script and the add-in command call the same function.
  - This avoids two diverging implementations and makes the model script-rebuildable.
- **Pass values as Fusion expressions, not just numbers.** Read
  `ValueCommandInput.expression` so user-entered expressions remain parametric.
- **Namespace generated parameter sets** (`pot1_*`, `holder1_*`) when the command
  can create multiple independent instances. Scan for the next free prefix and
  use derived parameters that reference that prefix.
- **Keep generated designs rebuildable.** Some topology changes cannot be driven
  by parameters alone: feature counts, optional drainage holes, sampled spline
  profiles, hex-pocket geometry, or one-off variation are baked into the
  timeline. Document which changes need a rebuild.
- **Return warnings separately from hard errors.** A `WARNINGS` list is useful:
  skipped fillets or clamped dimensions should not necessarily fail a build, but
  they must be visible in the dialog/log.
- **Initialise dialogs from the document, not only defaults.** Infer current mode
  from parameters, component names and feature names so reopening the command
  edits the existing design rather than resetting it.
- **Scale beyond one command with a command-per-module layout.** Keep each command
  in its own module with its ids, resources and `start`/`stop`;
  `commands/__init__.py` simply calls those in order. This is easier to maintain
  than one monolithic add-in file once the second command arrives.
- **Use a small event-helper.** The Autodesk `fusion360utils.event_utils` pattern
  creates the correct handler subclass, stores a reference, and catches exceptions
  at the handler boundary. Whether copied or reimplemented, it removes a lot of
  repetitive scaffolding. The canonical implementation reflects on the event's
  type annotation to find the right handler subclass at runtime —
  `sys.modules[event.__module__].__dict__[event.add.__annotations__['handler']]`
  — so a single `add_handler(event, callback, local_handlers=local_handlers)`
  call replaces all the subclass boilerplate. Pass `local_handlers` per-command
  so each command's handlers can be cleared independently; omit it to use the
  global list cleared by `futil.clear_handlers()` in `stop()`.
  The companion `general_utils.py` provides `log()` (always `print()`s for IDE
  visibility, writes errors to `FileLogType`, writes to the Text Commands palette
  only when `config.DEBUG` is true) and `handle_error(name)` (logs at
  `ErrorLogLevel`, optionally shows a message box).

## 2. Add-in lifecycle and command scaffolding

Typical structure:

1. `run(context)` creates/reuses command definitions, connects `commandCreated`,
   and adds controls to panels.
2. `commandCreated` creates inputs and connects `execute`, `executePreview`,
   `inputChanged`, `validateInputs` and usually `destroy`.
3. `stop(context)` removes controls/definitions and clears handler references.

Practical rules:

- Keep Python references to every event handler (`_handlers` or per-command
  `local_handlers`); otherwise they can be garbage-collected.
- Clear those references in `stop` or `destroy` as appropriate.
- On start, delete an existing command definition with the same id if it may
  have survived a failed previous run.
- Set `command.isExecutedWhenPreEmpted = False` for modal model-building commands.
- Use stable, unique command ids and input ids. Table-row inputs need unique
  ids; encode the row number in the id because table children do not expose an
  elegant row-number property.
- Resolve add-in-relative files with `os.path.realpath(__file__)`; a symlinked
  add-in folder must still find sibling files.
- The manifest can set `runOnStartup`; still test both startup loading and
  manual start/stop because cleanup bugs often only appear on reload.
- Keep the manifest's application/add-in id stable across versions; do not
  regenerate it casually or Fusion treats it as a different add-in. Resource
  paths can be relative when resources ship inside the add-in bundle.
- Toolbar icons are ordinary files under `resources`; Autodesk's sample layout
  includes 16/32/64 px sizes plus `@2x` and disabled variants where needed.
  Verify the icon in both Fusion theme variants if the command ships publicly.
- Namespace command ids with company/add-in/command (`Company_AddIn_Command`)
  as the newer Autodesk samples do. It avoids collisions with other add-ins.
- If the add-in creates its own toolbar tab/panel, create each one only when
  missing and delete it in `stop` only when empty; users may have other commands
  there.
- Use `command.isAutoExecute = True` for commands that intentionally have no
  dialog/input phase.
- Scripts and add-ins have different lifecycles. Script samples often call
  `cmdDef.execute()` directly, use `adsk.autoTerminate(False)`, and terminate in
  `destroy`; an add-in should instead register in `run` and clean up in `stop`.
  If re-running a script-style command, delete the old command definition first
  or inputs/handlers can accumulate.
- `activeDocument.dataFile` is `None` for unsaved cloud documents. Some cloud
  operations require a saved document: inserting an external component with
  `occurrences.addByInsert(dataFile, matrix, True)` is one example.
- A command whose `commandCreated` wires neither inputs nor an `execute` handler
  can hard-crash Fusion during command teardown — no traceback, the application
  just dies. Even when a command needs no input UI, mirror the lifecycle of
  working zero-input commands: wire a real `execute` handler and do the work
  there or on `destroy`.
- Never pass `None` to `command.execute.remove(...)` in a destroy handler; guard
  it when the execute handler may not exist. SWIG-bound calls with null arguments
  can crash at C++ level where Python `try/except` cannot help.

## 3. Dialog input handling

- Save selected entities when `inputChanged` fires. Selection inputs may be
  cleared when OK is pressed, so do not rely on reading them only in `execute`.
- Use `addSelectionFilter` and `setSelectionLimits` to constrain selections.
- Infer related entities where possible: derive a body from a selected face and
  fill the body selection input automatically.
- Disable irrelevant inputs rather than hiding whole sections when users need
  to see the model structure.
- Consider keeping groups expanded if expanding/collapsing them should not
  abort an expensive preview; treat any input change as preview-aborting.
- `skipValidate` or an initialization flag is useful while constructing inputs,
  because validation may fire before the dialog is complete.
- Do not assume numeric input means a plain number: prefer expressions for
  dimensions so users can type parameter references and units.
- `inputChanged`'s `args.inputs` can be a nested child collection when the input
  is inside a tab/group. Normalize to the owning command's root inputs before
  using `itemById` (use `args.inputs.command.commandInputs` when available;
  several samples use `args.input.commandInputs`).
- Use `selectionEvent` for dynamic rejection (`args.isSelectable`) when simple
  selection filters are insufficient. `inputChanged` can also infer and fill
  complementary selections automatically.
- File/folder browse buttons belong in `inputChanged`: create the dialog, seed
  `initialFilename`/`initialDirectory`, and copy the chosen path back into the
  string input. Use `createFileDialog`/`createFolderDialog`; the CAM product's
  `genericPostFolder` is a useful starting directory for post processors.
- `DistanceValueCommandInput.setManipulator(origin, direction)` gives in-canvas
  manipulation. Hide those inputs until meaningful, degrade preview during
  `mouseDragBegin`/`mouseDragEnd`, then call `command.doExecutePreview()` once
  at drag end instead of rebuilding continuously.
- For simple script-style prompts, `ui.selectEntity(prompt, 'Edges,SketchCurves')`
  accepts comma-separated entity filters.
- **`addValueInput` can throw on a bad initial expression, and that kills the
  whole `commandCreated` handler.** `ValueInput.createByString` does not evaluate
  anything, so it never raises; the failure surfaces inside `addValueInput` as
  `RuntimeError: 2 : InternalValidationError :
  input->evaluateStringAndUpdateUI(...)`. It happens with stale or
  not-yet-existing references, e.g. a remembered value
  `'my_pin_pcd / 2'` while that user parameter does not exist yet. If it escapes,
  no event handlers get wired and the command opens **empty and dead with no
  error in Fusion's UI** — it looks exactly like "the add-in does nothing", even
  though `run()` and the toolbar button are fine.
- Build dialog inputs defensively: per input, try the remembered expression,
  then the default, then `ValueInput.createByReal`; log which value failed.
  Wrap `CreateCommandInputs` in try/except inside `commandCreated`, show the
  traceback in a text box input, and register the command handlers **after** it
  so a broken dialog can still be cancelled cleanly.
- Sanitize settings loaded from document attributes against the parameters that
  actually exist before feeding them into inputs.
- Diagnose "add-in does nothing": the toolbar button existing proves `run()`
  succeeded, so the failure is later. Check
  `~/Library/Application Support/Autodesk/Autodesk Fusion 360/<userid>/logs/AppLogFile*.log`
  for `API(<AddInName>):` lines and full tracebacks. `ConsoleLogType` messages
  (e.g. `DEBUG=True` logging) go only to the Text Commands window and do **not**
  reach that file — `FileLogType`/`ErrorLogLevel` does.
- **When Fusion crashes outright, the CER reports name the add-in command that
  was last running.** `~/Library/Application Support/Autodesk/CER/<hash>/<n>/dmpuserinfo.xml`
  (`AppCDATA` element) lists the last UI actions in order, e.g.
  `<Company>_<AddIn>_<Command>; CancelCommand; ConstrainedOrbitCommand;` —
  a sequence of open/cancel/orbit with no OK is a strong hint that the command
  was crashing while being created or torn down. CER entries also record the
  build number, so compare against the Fusion version where the crash happened;
  if the add-in was crashing in the version current *now*, it would be present in
  the startup `Running Add-In Name:` list of the newest `AppLogFile*.log`. A
  local add-in that is not in that list has not been started this session.
  Local add-ins are started from the AddIns folder (symlinks work); the
  `Fusion360_*_addins_to_load.xml` / `*_cached_addins.xml` files list only
  built-in and app-store add-ins, so their absence there proves nothing.

### HTML palettes and browser inputs

- Use `BrowserCommandInput` when the HTML UI belongs inside the command dialog;
  use `ui.palettes.add(...)` when it should remain docked/floating after the
  command.
- Python-to-HTML communication is `sendInfoToHTML(action, jsonString)`;
  HTML-to-Python arrives through `command.incomingFromHTML` for browser command
  inputs or `palette.incomingFromHTML` for palettes. Keep messages small,
  explicit and JSON-encoded.
- Palettes need lifecycle cleanup: delete the palette when closed/stopped and
  explicitly remove application-level handlers such as `ui.commandStarting` or
  `ui.activeSelectionChanged` when no longer needed.
- `useNewWebBrowser=True` is worth using for new palette work.
- If you reflect over API objects for diagnostics, expect individual property
  reads to throw. Catch errors per member rather than abandoning the whole object.

## 4. Validation without event loops

`validateInputs` can fire at arbitrary times, not only after deliberate edits.

- **Never assign the same tooltip/text repeatedly.** Fusion treats even an
  unchanged assignment as an input change, which can retrigger validation and
  `executePreview`, causing a continuous rebuild loop. Dirty-check every write:

  ```python
  if status.text != message:
      status.text = message
  ```

- Validate numerically in plain Python before building. Mirror the geometry in
  simple math; do not rely on a feature failing later.
- Map each error to the fields that caused it and expose that in tooltips or a
  validation text box.
- Validation does not prevent previews from running. Re-check preconditions in
  the execute/build path too.
- Distinguish hard validation errors from model-side clamps/warnings. Refuse
  impossible inputs, but merely clamp and report a warning when the result
  remains meaningful.
- When validating features on tapered/curved stock, evaluate dimensions **at
  the height/location of the feature**, not only at a convenient reference
  plane.
- Validate paths as filesystem paths, not just non-empty strings. Check that a
  post processor file ends in `.cps` *and* `os.path.isfile` succeeds.
- Validate output filenames by trying to create the file early when the name is
  derived from user-controlled setup/part names. Characters legal in Fusion can
  be illegal in filenames (`/`, quotes, colons on some platforms).
- Put hard guardrails around destructive output cleanup. Count the files that
  would be deleted and refuse to delete a folder containing many
  unexpected/non-G-code files. Never implement recursive delete as a bare user
  checkbox without such a sanity check.

## 5. Preview is a transaction, not a free preview pass

This is the most fragile part of a model-building add-in.

Key behavior:

- `executePreview` fires on every input change, even when the user did not ask
  for a build.
- Model changes made in `executePreview` are rolled back with the preview.
- **Command-input changes made inside `executePreview` are also rolled back.**
  Therefore a preview cannot reliably write its status label directly.
- Any input change — even expanding a group, editing the status label, or
  toggling Live Preview off — can abort the current preview.
- Fusion may call `executePreview` again after the build, for example when
  changed user parameters revalidate.

Robust pattern:

- Keep explicit preview state: `previewPending`, `previewValid`, `force`,
  `status`.
- The Preview button or a model-input change sets `previewPending`.
- Live Preview controls whether ordinary model-input changes actually build.
- If no build is wanted but a valid preview already exists, set
  `args.isValidResult = True` to preserve it. Do not blindly mark a no-op
  preview valid before anything has built.
- On successful build set `args.isValidResult = True`; on failure do not use
  `executeFailed` unless you want Fusion's own error dialog.
- To display preview status, store it on the preview handler and fire a custom
  event. The custom-event handler writes the dialog text after the preview.
- Writing that label is itself an input change and aborts the preview, so force
  one rebuild; the rebuild produces the same label and the loop stops.
- Non-model input changes that abort a valid preview should force the same
  preview to rebuild if it must not vanish.

Additional lessons:

- Gate expensive previews with an "inputs changed since last preview" flag.
- Do not increment persistent counters or write persistent settings during a
  preview; increment only in the real execute path.
- Preview can run with invalid/incomplete inputs; geometry code must fail soft.

### Custom-graphics previews

For previews that do not need real temporary timeline features:

- Build temporary B-rep geometry with `TemporaryBRepManager` and display it in
  `rootComponent.customGraphicsGroups.add()` using translucent
  `CustomGraphicsSolidColorEffect`.
- Delete every custom graphics entity on input changes and again in `destroy`;
  check `isValid` before deleting because some may already be gone.
- This avoids the model-transaction rollback churn of `executePreview`, but it
  is only a visual approximation: final geometry still has to be built in the
  real execute path.
- It pairs well with drag manipulators: show only coarse graphics while
  dragging, then refresh the full preview on mouse release.

## 6. Parameters, units and expressions

- Fusion's internal length unit is centimetre. `MM = 0.1` is a useful constant;
  remember that API `.value` is internal units while user-facing expressions are
  usually mm.
- Angles are radians in API values but degrees in Fusion expressions.
- Convert explicitly: multiply internal cm by 10 for mm and use `math.degrees`
  for angle inputs.
- Keep `ValueCommandInput.expression` when the expression must remain parametric;
  when a number is needed, evaluate it with
  `unitsManager.evaluateExpression(input.expression, targetUnits)` rather than
  parsing the string yourself. Use the document length unit for lengths and be
  explicit about radians/degrees for angles.
- Unitless parameters use units `''`; do not blindly append `mm` to ratio or
  count parameters.
- For checkbox-backed model parameters, use explicit unitless `0`/`1`
  expressions. Read `BoolValueCommandInput` as `'1'`/`'0'` and interpret
  existing numeric parameters with `bool(parameter.value)`.
- A parameter expression can only reference parameters created earlier. Keep
  derived-parameter definitions in dependency order.
- Fusion expression function arguments use semicolons, e.g.
  `max(front_count - 1; 1)`.
- Trigonometry in Fusion expressions uses degrees.
- Sketch distance dimensions are unsigned. Use `abs(...)` in expressions when a
  coordinate can become negative.
- Read existing user parameters back into dialogs instead of resetting them:
  initialise inputs from `design.userParameters.itemByName(key).expression`.
- If a rebuild script owns parameters, decide which are user-switched and must
  be preserved and which are regenerated.
- Removing stale parameters is dangerous when dependents still reference them;
  migrate references first.
- Validate expressions loaded from persisted settings with
  `unitsManager.evaluateExpression`; delete invalid expressions rather than
  reusing them blindly. Renaming or removing a parameter is the usual cause
  (seen in a furniture add-in: nested settings kept `"thickness + 2"`-style
  expressions after a rename, so `load_settings` now walks the settings
  recursively and drops any expression that no longer evaluates, and the dialog
  falls back to defaults).
  Note this only catches expressions that reference *parameters*; a stale
  expression that still parses but is wrong semantically will not be caught.
- Derive secondary dimensions as parameter expressions instead of independent
  inputs.
- Pattern counts and other quantities are unitless even when derived from
  lengths. Convert dimensions explicitly (for example `length / 1mm`, using the
  document's length unit) before using `floor`/`ceil`, and do not give count
  parameters a length unit just because the inputs were lengths.
- Balance editability against parameter clutter. Creating a full parameter set
  per processed face can make the parameter dialog noisy and make synchronization
  with the user's own parameters harder. Use parameters where users will
  genuinely edit; bake or rebuild elsewhere.
- `design.allParameters` includes model/system parameters as well as user
  parameters. Use `design.userParameters` when importing/exporting values the
  user is meant to edit. When serializing, tolerate `.unit` access failing and
  store name, unit, expression, comment and value separately.
- Parameter import is dependency-sensitive: a row can fail because it references
  a parameter later in the CSV. Retry failed rows in multiple passes rather than
  treating the first failure as final. Update the known-name set after each
  successful add and iterate over a copy/worklist rather than mutating the retry
  list being traversed.
- Historical caveat: a driven sketch dimension's `ModelParameter` exposed the
  right value, but its name could not be referenced in expressions like a
  `UserParameter`. Test the current Fusion build before designing a feature that
  depends on measured model parameters; use explicit user parameters or rebuild
  logic if needed.

## 7. Components, occurrences and entity references

- Create construction geometry and features in the component that owns the
  target body/face, not automatically in root or the active component.
- `body.moveToComponent(occurrence)` moves a body into a new component.
- Non-root component operations often need assembly-context proxies:
  `entity.createForAssemblyContext(occ)`.
- Conversely, selected entities can be proxies. A `_native()` helper that
  unwraps `.nativeObject` is useful when the underlying owning entity is needed.
  Know which representation each API expects.
- UI selection is context-sensitive too. To select an entity owned by an active
  subcomponent, create its proxy with `createForAssemblyContext` through an
  occurrence before `ui.activeSelections.add`. Enumerating
  `root.allOccurrencesByComponent(comp)` is the way to find the active occurrence
  when there is no simple active-occurrence property.
- Mirroring occurrences across component boundaries can fail with
  `NONROOT_OCCURRENCE_PATH_ROOT`. Test mirroring in the root component with a
  root plane, or mirror bodies rather than occurrences. Mirror inputs must all
  be the same entity type.
- Attributes on B-rep entities can outlive their parent face/edge. `attribute.parent`
  may be `None` after the entity is consumed, and can later become valid again
  if the entity returns. Always null-check it before use.
- Topology-changing operations invalidate cached entity references. Check
  `face.isValid`/`body.isValid` and re-acquire or re-categorize faces after each
  split, cut or extrusion instead of carrying stale references forward.
- `Application.activeDocument` has no setter; use `doc.activate()`.
  `documents.add()` makes the new document active.
- Check `design.designType` and require `ParametricDesignType` when the design
  must have user parameters/timeline features.
- Do not assume Z-up. If "top", "bottom", "left" or "right" matter, query
  `app.preferences.generalPreferences.defaultModelingOrientation`.
- `BRepBody.opacity` exists (0–1), and appearances can be assigned per body.
  Prefer copying/searching materials or appearances by library/name over fixed
  library indices. Search `app.materialLibraries` by name and cache library
  contents when feeding a filtered dropdown.
- Material assignment differs from appearance assignment. For a selected
  occurrence, expand it to the component's bodies before assigning `body.material`;
  an occurrence-level appearance may instead be the intended override.
- `occurrences.addExistingComponent(component, transform)` creates another
  occurrence/instance of the *same* component; it is not an independent copy.
  Use `selectedOccurrence.sourceComponent` when placing the new instance beside
  the original.
- To "move" bodies parametrically, copy them with `body.copyToComponent(newOccurrence)`
  and remove the originals with a `removeFeatures` entry. Prefer that timeline
  entry over a bare `deleteMe` when the removal should remain part of the
  editable design history.
- Deleting the final occurrence of a component deletes the component itself.
  Capture names/tokens before deleting occurrences.
- `body.parentComponent` is the owning component; use it for feature/sketch
  creation. `body.copyToComponent`/`createForAssemblyContext`/native objects are
  easy to mix up, so state the intended context in helper names.
- Never pass an entity that lives in an inactive sketch or another edit context
  to `ui.activeSelections.add`; Fusion hard-crashes instead of raising.
  Browser-select the owning sketch or body instead.
- For "act on whatever is already selected" commands, scan `ui.activeSelections`
  in `commandCreated`; if a valid entity is present, skip the picking inputs
  entirely but still wire a normal execute/destroy lifecycle.
- Selections made while a command is running can be discarded when it ends.
  Defer both the selection and any fragile cross-context reads to a registered
  post-command custom event fired from the destroy handler.

## 8. Sketch and construction-geometry gotchas

- Do not assume sketch axes match model axes. Use `modelToSketchSpace` and
  `sketchToModelSpace`.
  - On the XZ plane, model `(x, 0, z)` can map to sketch `(x, -z)`.
  - On a YZ-offset construction plane, sketch X may map to model `-Z` and
    sketch Y to model `+Y`.
  - A cap plane's sketch axes can be transposed.
- Fusion chooses the rotation of some sketch/profile planes itself. If downstream
  geometry depends on that rotation, measure the actual plane axes at build time
  and write any derived measurement back into parameters.
- For a `setByOffset` plane, the signed offset may be hidden in
  `plane.transform.translation.y`; keep a sign fallback if Fusion reports ~0.
- `sketchLines.addTwoPointRectangle` does not add horizontal/vertical
  constraints. Add them explicitly.
- Two dimensions from the origin can over-constrain a rectangle. Dimension one
  corner from the origin and the height/width from that corner instead.
- Do not dimension spline-driven sampled edges as if the spline were stable:
  a wrong driving dimension can drag the whole profile across a revolve axis.
  Anchor endpoints and treat the sampled points as the parametrisation.
- `sketchArcs.addFillet` wants the points at the corner being filleted and
  trims both lines. Fillet rectangle corners one at a time and re-read the new
  endpoints before the next corner.
- `sketch.isComputeDeferred = True` can help while constructing complex
  profiles, but re-enable computation and validate profile count afterwards.
  Toggle it off temporarily before creating profile-dependent features.
- Re-fetch `sketch.profiles` after editing a sketch. Cached profile objects can
  no longer represent the intended region.
- Closed curves such as circles do not have `startSketchPoint`/`endSketchPoint`;
  accessing them can raise.
- For intersection/model-space work, use `sketchCurve.worldGeometry`, not the
  sketch-local geometry. To draw a free `Curve3D` result into a sketch, transform
  it by the inverse of `sketch.transform` first.
- When sketching on an existing face, projecting its boundary edges gives stable
  references for constraints and pattern directions. Mark those projected lines
  construction (`line.isConstruction = True`) so they do not create extra profiles.
- A face evaluator's `parametricRange()` is parameter-space information, not a
  universal world-size measurement. Prefer edge lengths or bounding boxes for
  user-visible dimensions.
- Validate generated profiles numerically before revolving/extruding: no negative
  radii where impossible, no zero-length edges, no self-intersections and exactly
  the expected number of profiles.
- Sketch points are interpreted in the sketch's own coordinate system. A nonzero
  sketch Z does not move a rectangle onto another side face. Create/select the
  correct construction plane (often an offset plane) and express coordinates in
  that plane.
- Name helper planes/sketches/features deliberately; Fusion may suffix names
  when related objects share names. When detecting existing features later,
  match deliberate prefixes rather than exact names.
- `SketchEntity.referencedEntity` is the way to find what a projected or
  included curve/point came from: valid when `isLinked`/`isReference` is true,
  `None` when the link is non-parametric or broken (older versions threw or
  crashed for face projections; treat every read as suspect). The source may be
  a sketch entity, edge, vertex, or construction geometry in a *different*
  sketch or component, so handle it with the inactive-edit-context rules in
  section 7.

## 9. Feature-building gotchas

### Construction planes, holes and sweeps

- The construction-plane API supports many creation modes beyond offset:
  `setByAngle`, `setByTwoPlanes`, `setByTangent`, `setByTwoEdges`,
  `setByThreePoints`, `setByTangentAtPoint` and `setByDistanceOnPath`.
  After creating one, inspect `healthState`/`errorOrWarningMessage` rather than
  assuming success.
- Simple holes can be placed from sketch points with
  `holeFeatures.createSimpleInput(diameter)`,
  `setPositionBySketchPoints(collection)` and `setDistanceExtent(distance)`.
  This is much easier than cutting cylinders when the hole semantics are enough.
- For sweeps, `features.createPath(entity)` accepts an edge or sketch curve and
  `setByDistanceOnPath(..., 0)` creates a start plane. Convert the plane origin
  with `modelToSketchSpace` before sketching the profile.
- Thread features do not need hand-modelled thread data:
  `threadFeatures.threadDataQuery.recommendThreadData(...)` and
  `allDesignations(...)` can choose the nearest standard size/pitch; set
  `threadInput.isModeled = True` only when modeled geometry is needed.

### Revolves and axes

- `revolveFeatures.setAngleExtent(True, a)` uses `a` as a half angle: the result
  spans `2a`. Check volume/bounds after sector revolves.
- A revolve profile must not touch or cross the axis (`ASM_WIRE_X_AXIS`); leave
  a sliver or split the profile as needed.
- Revolve direction follows the axis/plane normal. Positive angles may be
  clockwise from the expected viewpoint; normalise using the axis direction.
- `ConstructionAxisInput.setByLine` and `setByPlane` can raise
  "Environment is not supported". Build an axis with `setByTwoPlanes` instead.
- `ConstructionAxis.isVisible` is read-only; use `isLightBulbOn` on helper
  planes/axes to hide them.

### Patterns, mirrors and moves

- Circular patterns reject a 0° total angle even with quantity 1. Use a derived
  expression such as `angle_per_instance * max(count - 1; 1)`.
- Pattern a join **feature**, not bodies, when a parametric quantity should
  add/remove joined instances. A cylindrical face can itself be the circular
  pattern axis, so a separate construction axis is not always needed.
- A circular pattern of a sweep-join along a chained path may shear rather than
  transform rigidly. Prefer patterning extrude/revolve joins.
- A combine-join of a consumed body cannot be patterned
  (`IDENTICAL_TARGET_AND_TOOL_BODY`).
- Fillets inside circular patterns can fail with "no fillet edge found"; fillet
  after the pattern or apply per-instance fillets after assigning junction edges.
- Rectangular patterns expose `distanceOne/Two` and `quantityOne/Two` as
  parameters after creation; these can be given expressions and meaningful
  names. Keep counts unitless.
- `AdjustPatternCompute` is safer when patterned cuts may merge or interact;
  `IdenticalPatternCompute` is faster but assumes identical instances. Inspect
  `pattern.healthState` rather than assuming the chosen compute mode worked.
- Direction edges/lines used by a pattern can be invalidated by later cuts.
  Create and pattern the primary cut before corner cuts that would destroy the
  edge references.
- Restrict cuts to their intended target with `extrudeInput.participantBodies =
  [body]` when several bodies overlap; otherwise neighboring geometry can be
  consumed accidentally.
- `OffsetStartDefinition` lets an extrude/cut begin offset from the profile
  plane/face. It is useful for margins from an edge, but signs are easy to get
  backwards; verify against bounding boxes or a measure.
- Choose extrude operations deliberately. `NewComponentFeatureOperation` creates
  a separate component per extrusion; use `JoinFeatureOperation`,
  `CutFeatureOperation` or `NewBodyFeatureOperation` when the intent is a
  joined/cut/new body in the current component.

### Fillets

- Complex rims often need several fillet features, not one giant edge set.
- Tangent chaining is sometimes necessary (`ASM_BL_END_TOO_CMPLX`) but can also
  consume edges you did not intend. Use `tangent=False` where the fillet must
  stay exactly on the selected edges.
- Identify edges robustly:
  - circle-centre tests work even for clipped circular arcs;
  - sampled points along an edge are more reliable than a parameter midpoint
    for closed loops;
  - plane tests fail on curved/bulged faces;
  - expect clipped mouths to become multiple pieces, including `NurbsCurve3D`.
- Treat fillets that cannot find edges as warnings when the rest of the model
  remains meaningful; optionally fall back to smaller radii.

### Cuts, splits and ordering

- Feature order matters. Cut after blends if the cut would split junction edges
  needed by those blends; conversely, apply large root blends before smaller
  later features split their edges into stubs.
- Symmetric cuts can avoid leaving slivers on bulged/irregular geometry.
- For tilted embedded objects, pocket depth must include the projected tilt of
  the end face, not just embed depth.
- A pocket/cut starting plane may need to sit outside a curved face by the
  radial surface offset, not merely a flat axial sum.
- Split-body results must be count-checked; fewer/more bodies than expected is
  a model-state error, not a minor detail.
- `timelineGroups.add` has failed with `InternalValidationError` for some
  in-component feature sets. Treat timeline grouping as cosmetic and optional.

## 10. Geometry verification and model validation

- `feature is not None` or `ok: true` is not proof of the intended geometry.
  Verify volume, bounding boxes, profile counts, body counts or interference.
- Use Inspect > Interference in Fusion for touching/intersecting bodies.
- Check that cuts actually removed material and joins actually touched.
  Positions of cylinders/holes should come from topology, not centre of mass of
  a symmetric part.
- Use `app.measureManager.measureMinimumDistance(face.geometry, edge.geometry)`
  for entity clearances where possible instead of approximating with bounding
  boxes; remember the result is in internal units.
- Build small reproduce/debug scripts for API bugs. Isolate behaviour outside
  the full add-in.
- For visual regression comparison, store `viewport.camera`, restore the saved
  camera before capturing, call `viewport.saveAsImageFile(path, width, height)`,
  then restore the user's camera.
- Keep the model script-rebuildable before running experimental scripts.
- Use `OrientedBoundingBox3D` for box-like envelopes: create it from centre,
  direction vectors and dimensions, copy it, adjust dimensions, then pass it to
  `TemporaryBRepManager.createBox`. Principal-axis alignment is not a proven
  recipe; treat arbitrary rotation alignment as unverified.
- Temporary B-rep booleans mutate the target temporary body in place
  (`booleanOperation(target, tool, DifferenceBooleanType)`). To insert the
  result in a parametric design, create/edit a base feature and use
  `bRepBodies.add(body, baseFeature)`; direct modeling can add the body without
  the base feature.

## 11. MCP and automation-specific notes

- The MCP script context cannot reliably drive UI commands:
  `CommandDefinition.execute()` can return without `commandCreated` firing.
  Test real command dialogs in Fusion itself.
- MCP script globals persist between script calls and the server calls
  `run(context)` after the script body. A leftover `run` from an earlier script
  can execute unintentionally; define or clear `run` in test scripts.
- A script that raises is rolled back by the MCP server, but still save real
  work before document-creating scripts.
- There is no public Generative Design API. The workspace exposes command
  definitions, but study creation/solving is UI-only and hidden commands cannot
  be driven reliably from the MCP script context.
- Useful workflow pattern:
  - rebuild with `fusion_mcp.py script <model>.py`;
  - rebuild variants/export with a separate script;
  - capture screenshots with the MCP screenshot query;
  - manually validate dialogs in Fusion.

## 12. Fabrication automation and CAM lessons

- Record measured plane-axis mappings next to the builder. Mappings such as
  "XZ offset by d: y=d, x=u, z=-v" are easy to forget and painful to rediscover.
- Where possible, build parts in place on expression-driven construction planes
  instead of building at origin and relying on occurrence transforms. It keeps
  joinery and dimension references simpler.
- For flat parts, the thinnest bounding-box axis often identifies the sheet
  thickness direction. A mid-thickness plane plus `sketch.projectCutEdges(body)`
  produces the profile a router needs; export it with
  `createDXFSketchExportOptions`.
- `copyToComponent` plus move features can create a flat CAM layout while
  leaving the assembled model intact. Hide assembled occurrences so CAM sees
  only the layout component.
- CAM selections on arranged/instanced bodies need assembly-context proxies,
  just like modelling operations: `body.createForAssemblyContext(occurrence)`.
- CAM operation parameter names and value wrappers are inconsistent. Use small
  tolerant setters, check `itemByName` for `None`, and treat failed optional
  assignments as non-fatal only when they truly are optional.
- CAM height ordering matters: top < feed < retract < clearance. "From contour"
  bottom height stops at the selected face; through-cuts usually need stock
  bottom plus an offset.
- Toolpath generation is asynchronous. Poll the future with `adsk.doEvents()`
  and report `hasToolpath`, `isToolpathValid`, `hasError` and `hasWarning`.
- After post-processing, inspect the output Z range or another simple invariant
  to prove the toolpaths cut the flat layout rather than the assembled model.
- Access CAM with `doc.products.itemByProductType('CAMProductType')` followed
  by `adsk.cam.CAM.cast(product)`. A selected setup in the browser has
  `setup.isSelected`; activating/selecting individual operations is not the same
  thing.
- Preserve browser-order sequencing even when processing only a subset: walk all
  setups for numbering, then skip unselected or suppressed ones. This prevents
  sequence numbers changing just because the user selected a subset.
- If `cam.checkToolpath(setup)` is false, call `cam.generateToolpath(setup)`;
  the returned generation status must be polled until `isGenerationCompleted`.
- `cam.postProcess` can return before the post processor's output file is
  visible/complete. Sleep and retry with exponential backoff; failures can also
  mean the post wrote a different extension than expected, so inspect the actual
  output folder.
- Manual CAM operations may have no toolpath (`op.hasToolpath == False`). If
  posting operation-by-operation, group them with the preceding/following real
  operation instead of assuming every operation produces independent G-code.
- Set `PostProcessInput.isOpenInEditor = False` for batch work.
- `sketch.saveAsDXF` writes splines as splines. If a downstream cutter requires
  polylines, use each spline evaluator's `getStrokes(minP, maxP, tolerance)` and
  remember fitted, fixed and control-point splines are separate collections.

## 13. Cloud documents, export and batch processing

- Opening many cloud documents is intrusive: Fusion activates each document and
  can steal focus continuously. Warn users that batch export makes the machine
  effectively unusable, or require an explicit confirmation.
- Use a lazy-document wrapper: open once, export every requested format, and
  close with `document.close(False)` in a `finally`/context-manager path so a
  failure does not leave dozens of documents open.
- Project and folder ids are more durable than display names. Persist those ids
  in saved settings; a renamed folder can still be found, while a
  deleted/recreated same-name folder cannot.
- `DataFile.versions` was observed in lexicographic version-number order rather
  than numeric order (`... 11, 10, 1` near the end). Sort explicitly by
  `versionNumber` and validate that the newest entry matches `file.versionNumber`.
- Export visibility is format-sensitive: hidden bodies are excluded from STL,
  STEP and similar geometry exports but not from Fusion archive (`f3d`) output.
  If "unhide all" is needed, recurse through occurrences and set body, mesh,
  sketch-folder, bodies-folder and occurrence light bulbs on. Export `f3d`
  before mutating visibility if you want its thumbnail to reflect the user's
  original view.
- `rootComponent.createThumbnail(256, 256, 'PNG').getAsBase64String()` yields
  base64 image data that can be decoded and written into an `f3d` archive zip
  as `FusionAssetName[Active]/Previews/small.png` when a thumbnail is missing.
- Sanitize output filenames and avoid collisions. Replace Windows-hostile
  punctuation and append a short hash of the original name when any substitution
  occurred (e.g. `Model 1/2` and `Model 1 2` otherwise collide).
- Treat export as sync when appropriate: skip existing outputs, optionally also
  recognize archived/compressed copies, and set exported file `mtime` from
  `dataFile.dateModified` so downstream backup tools see document modification
  order rather than export time.
- `app.data.activeFolder` can define the root of a batch operation when users
  expect "export the folder currently open in the data panel".
- Give long batch operations a progress dialog: set the maximum to the real
  setup/document count, update `message` and `progressValue` per item, stop on
  `wasCancelled`, and hide the dialog on every exit path. Briefly nudge
  `progressValue` to force the initial display.
- Drawing documents are a separate path: cast the product with
  `adsk.drawing.Drawing.cast(...)`, use the drawing export manager and
  `createPDFExportOptions`; design export options do not apply to `f2d` files.

## 14. Dependency/timeline analysis add-ins

- Timeline order is not the same as dependency structure. A feature can depend
  on multiple inputs and one input can feed several downstream branches; model
  it as a directed graph, not necessarily a tree.
- `Timeline.item(i).entity` may be `null`; not every timeline entry exposes a
  public API entity.
- There is no universal dependency-list property across feature types. Extract
  direct references feature-type by feature-type.
- Separate relationships into:
  - directly exposed references (high confidence),
  - inferred geometric relationships (lower confidence),
  - unresolved dependencies.
- Do not present downstream impact as a guarantee that features will break;
  dependency visibility is not the same as recomputation prediction.
- Prototype extraction first, then invest in a palette/tree/graph UI. Manual
  refresh is fine until extraction is trustworthy.

## 15. Persistence and settings

- Design attributes are useful for small JSON settings blobs. Store settings in
  `design.attributes` and validate expressions when loading — a stored expression
  can reference a parameter that was later renamed or never created, and feeding
  it straight into `addValueInput` kills the dialog (see section 3).
- Attributes are also useful for linking generated parameters to source entities,
  e.g. tagging two faces with a run id so an update command can find and
  re-measure them later.
- Remember preview rollback and B-rep orphaning: persistent counters/settings
  belong in real execution, and B-rep attribute parents must be validated.
- For user-facing state, prefer parameters or document attributes over hidden
  Python globals; globals vanish on reload and differ between MCP/add-in contexts.
- Version persisted settings. Store a version field in document attributes,
  migrate missing/renamed keys forward, and fall back to a local defaults file.
  This prevents old documents from breaking when the dialog gains new options.
- Do not persist dangerous destructive options as enabled defaults.
- Local settings files can live beside the add-in. They are appropriate for
  machine-local defaults; document attributes are better for per-design state.
- `design.findAttributes(group, name)` can scan a whole design. Attribute parents
  may be missing/orphaned; group results by parent `entityToken` and handle
  orphans separately when diagnosing persistence problems.

## 16. Logging, errors and testing checklist

- Log to both Fusion's log and a local add-in log file. Include command values
  and elapsed build time. Use `app.log(..., FileLogType)` for errors, and only
  use `ConsoleLogType` when a debug flag is enabled.
- Consider a permanent troubleshooting mode that writes a timestamped log beside
  the output/export directory. Batch exporters fail often enough that a
  user-attachable log is more useful than a one-off message box.
- Catch exceptions at event-handler boundaries; show concise errors to users
  and full tracebacks in logs.
- Do not show modal message boxes from preview unless absolutely necessary;
  they interrupt the command and can cascade during live editing.
- When Fusion hard-crashes with no traceback, Python exception handling is
  useless — the only practical bisect tool is a crash-tracing log: write one
  flushed line to a file *before* every risky API interaction (scanning the
  selection, reading a property, firing an event, adding to a selection). After
  the crash, the last line in the file is the step that killed Fusion.
- Before considering an add-in change done:
  - reload the add-in and verify controls/commands are removed and recreated;
  - run validation with valid and invalid inputs;
  - test preview on, preview off, explicit preview, and non-model input changes;
  - inspect the timeline for unhealthy features;
  - inspect interference and key dimensions;
  - verify editing generated user parameters updates the model;
  - verify rebuild preserves or intentionally resets parameters;
  - test in a non-root component if the command supports components;
  - test with both Y-up and Z-up if face orientation matters.

## 17. Reference projects and patterns

These are categories of well-implemented patterns found in Autodesk sample code
and open-source projects. When starting a new feature, look for an existing
example in one of these areas rather than writing from scratch.

- **Preview/state machine pattern**: explicit `previewPending`/`previewValid`/`force`
  flags with custom-event status display (see section 5).
- **Same model, two entry points**: a pure `build()` function callable from both
  the add-in command and a standalone script.
- **Multi-command add-in scaffold**: one module per command with its own
  `start`/`stop`, plus a top-level `commands/__init__.py` dispatcher. See
  Autodesk's SinterBox and Fusion360DevTools samples.
- **Attribute/settings versioning**: version field + forward migration + local
  defaults fallback (see section 15).
- **Validation-to-field mapping**: each numeric validation error mapped back to
  the specific input field, shown in tooltips or a status text box.
- **Multi-instance namespaced parameters**: scan for the next free `prefix_N`
  and derive all parameters under that prefix.
- **CAM flat-layout export**: `copyToComponent` + hide assembled model + export
  the layout component only.
- **Custom-graphics drag preview**: coarse temporary B-rep during drag,
  full rebuild on mouse release (see section 5).
- **Selection-driven rectangular pattern**: auto-select the opposite face after
  the first selection; project boundary edges as construction geometry for
  pattern direction.
- **Parameter CSV import with retry**: multi-pass dependency resolution (see
  section 6).
- **Camera-controlled visual comparison**: save/restore camera before/after
  `saveAsImageFile` (see section 10).
- **Spline-to-DXF polyline conversion**: `getStrokes` on fitted, fixed and
  control-point spline collections separately.
- **Sketch open-loop diagnostics**: endpoint-counting approach; handle
  `startSketchPoint`/`endSketchPoint` absence for closed curves.

## 18. Dev tools: Fusion360DevTools add-in

Fusion360DevTools (AutodeskFusion360/Fusion360DevTools on GitHub) adds a
dedicated **Fusion360DevTools** tab to the Design workspace. Install it once
and keep it available during development.

### ATTRIBUTES panel

- **Attributes – All**: lists every attribute in the active document. Use this
  to verify that your design attributes were written and to spot orphans.
- **Attributes – Selected**: lists attributes on the current selection only.
- **Attributes – Add**: manually adds an attribute, useful for setting up a
  test case without running the full add-in.

### DATA panel

- **Data Info**: shows hub, project, folder, lineage and version URNs for the
  active document, plus base64-encoded forms. Saves looking these up when
  building cloud data operations.
- **Close All**: closes every open document without saving. Useful for resetting
  state after a batch test run.

### INFO panel

- **API Object Explorer**: walks the API object model for whatever entity you
  select, following properties as you click them. Each property is shown with
  its value; integer properties are decoded to their enum name (e.g.
  `adsk.fusion.FeatureHealthStates.OKFeatureHealthState`). The explorer catches
  per-property read errors rather than aborting the whole object — the same
  pattern to use in any diagnostic code that reflects over Fusion objects.
- **User Interface Explorer**: shows the full tree of workspace → toolbar tab →
  panel → control → command-definition IDs. When adding a toolbar button,
  use this to find the exact `workspace_id`, `tab_id`, `panel_id` and
  `COMMAND_BESIDE_ID` to pass to the placement APIs — no more guessing IDs.
  Clicking a node copies ready-to-paste Python variable assignments to the
  clipboard.
- **Appearance Explorer**: every appearance and material applied in the
  document; lets you remove them interactively.
- **Command Stream**: registers `ui.commandStarting` and
  `ui.activeSelectionChanged` and streams each command id/name and the current
  selection entity types to a docked palette. Use this to discover the real
  command ID of any built-in Fusion command (run the command, read the stream),
  and to verify that your own command fires its lifecycle events in the right
  order. Duplicate consecutive commands are suppressed by default.

### TEST panel

- **Performance Capture / Stop / Show**: wraps `cProfile` around a session.
  Start capture, exercise the add-in, stop, and inspect the results palette.
  Profile before optimising — `executePreview` rebuild cost is often in an
  unexpected place.
- **Record Test / Run Test / Stop Recording**: records a command's input values
  and the design's physical properties (volume, mass, centre of mass) at
  execute time, then can replay those inputs and compare the resulting geometry.
  This is explicitly marked experimental and does not support all input types,
  but the record/compare pattern — snapshot `.f3d` + JSON inputs before,
  replay, compare `rootComponent.getPhysicalProperties` after — is worth
  copying even if the full framework is too fragile to use as-is.

### How Command Stream is implemented (useful pattern)

The command stream command creates a palette lazily on first execute, then
registers `ui.commandStarting` and `ui.activeSelectionChanged` as
**application-level** handlers (not command-level). It stores those handlers
separately from the command's own `local_handlers` list and removes them
explicitly when the palette is closed — the same lifecycle discipline required
for any long-lived palette that hooks application events.

## 19. Publishing to the Autodesk App Store

From the Bommer AU 2017 presentation (Jesse Rosalia) and the current APS
Marketplace publisher guidelines.

### Preparing for deployment

- **Ship all dependencies inside the add-in folder.** Assume nothing is
  installed on the user's machine beyond the standard Python built-ins that
  ship with the Python version Fusion bundles. Even common packages like
  `requests` must be vendored. Use `pip install -t ./lib -r requirements.txt`
  and import relatively: `from .lib import requests`.
- **Do not write into the add-in folder at runtime.** Use the OS application
  data directory for persistent state, settings and logs:
  - Mac: `~/Library/Application Support/<AppName>/`
  - Windows: `%LOCALAPPDATA%\<AppName>\`
  - The `appdirs` Python library (`appdirs.user_data_dir(appname, author)`)
    resolves the correct path on both platforms.
- **Always specify file encoding explicitly.** The default encoding on Windows
  varies by locale and may not support non-ASCII characters. Always pass
  `encoding='utf-8'` (and `newline='\n'` for CSV) to `open()`.
- **Bundle version consistently.** Use semantic versioning (e.g. `1.2.0`) and
  keep it in the manifest `version` field. The App Store reviewers use this for
  update management; plan release schedules and coordinate with the review team
  (they are global — give advance notice for time-sensitive launches).
- **Third-party library gotcha**: Python's `mimetypes` module scans for a
  `mime.types` file on the host machine; on some user installs the scan fails
  and the add-in can't start. Ship your own `mime.types` if you use `mimetypes`.

### Background thread rules

- Interact with the Fusion UI only through registered custom events —
  never from the worker thread directly.
- Do not call `thread.join()` synchronously in `stop(context)`. A thread
  blocked on the Python GIL will deadlock Fusion's shutdown. Set a flag
  (`worker.running = False`) and let the thread exit on its next iteration;
  use a short-timeout join with a fallback rather than an indefinite one.

### User identity and licensing

- `app.currentUser` / `app.userId` gives the Autodesk user identity. Use it
  to associate telemetry and to seed the Entitlement API check.
- The **Entitlement API** (`apps.autodesk.com/webservices/checkentitlement?
  userid=<id>&appid=<id>`) lets you verify whether the current user has
  purchased or is in trial for your app. The App Store requires this integration
  when you offer a trial or paid tier — submit without it and they will reject
  the trial. The app ID appears in the app's App Store URL.
- Do not collect PII (name, email, address, etc.) without a clear privacy
  policy. `app.currentUser` gives you an Autodesk user ID, not a name or email;
  treat it as opaque unless you explicitly request more via OAuth/APS.

### Submission and review process

- The submission form covers both the store-page content and reviewer guidance.
  Reviewers have seen a lot of add-ins; they can advise on information design
  and marketing — use that feedback.
- The bundle submitted is: `.py`/`.pyc` files + `.manifest` + `resources/`
  folder. The reviewers produce an installer (`.bundle`) for each platform you
  target. **You must test the installer they produce**, not just your raw
  source, before it can go live.
- First submission takes the longest — budget more than the stated two weeks.
  Updates are fast if you maintain coherent versioning and share your release
  schedule with the team early.
- Use the standard App Store installer Autodesk generates unless you have a
  specific reason not to (e.g. Bommer uses a custom installer for licensing
  reasons). The standard installer handles the per-user install directory and
  platform differences.

### Crash analytics and monitoring

- Wrap every event handler in an exception decorator that catches unhandled
  exceptions, formats `traceback.format_exc()`, and either shows a dialog (in
  debug mode) or silently reports to a cloud service (in production). Write a
  timestamped log file alongside the output directory for user-attachable
  crash reports.
- Log the Autodesk user ID, platform info (`platform.uname()`), and add-in
  version alongside every crash report so you can reproduce environment-specific
  failures.
- Use `ui.palettes.itemById('TextCommands')` to access the Text Commands
  palette programmatically; set `.isVisible = True` to surface it for in-session
  debugging without requiring the user to find it manually.

### IDE setup (PyCharm / VS Code)

- The Fusion API stubs live under the Fusion webdeploy production hash:
  - Mac: `~/Library/Application Support/Autodesk/webdeploy/production/<hash>/Api/Python/packages/adsk`
  - Windows: `%LOCALAPPDATA%\Autodesk\webdeploy\production\<hash>\Api\Python\packages\adsk`
- The hash changes on every Fusion update. Create a symlink from your project
  to `adsk-lib` → the hash path so you only need to update the symlink, not
  the IDE project settings, after each update.
- Match the Python version in your IDE (pyenv, venv) to the Python version
  bundled with Fusion to avoid false type errors.
