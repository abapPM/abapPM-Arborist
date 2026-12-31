# Arborist Changes Required for the apm Install Flow

## Purpose

This document describes the changes required in the separate `@apm/arborist` project so that apm can use Arborist to plan an installation before changing an SAP system.

The consuming apm application needs Arborist to:

1. Load the actual tree of packages currently installed in the SAP system.
2. Build an ideal tree after adding a requested registry package and resolving all transitive dependencies.
3. Produce a complete `ADD`, `CHANGE`, and `REMOVE` diff between those trees.
4. Preserve enough registry-manifest information on ideal nodes for apm to display an install preview and later execute that exact plan.
5. Provide the default SAP package from each resolved registry manifest.

Arborist must remain a planner. It must not create SAP packages, download or install tarballs, delete ABAP objects, or update apm persistence. Those mutations belong to the apm install command.

## Required Consumer Flow

The public Arborist API must support this sequence without hidden tree reloads:

```abap
DATA(arborist) = /apmg/cl_apm_arborist=>factory(
  registry                 = registry
  with_bundle_dependencies = abap_false ).

DATA(actual_tree) = arborist->load_actual_tree( ).

arborist->build_ideal_tree(
  add_packages = VALUE #(
    ( name = requested_name version = requested_version ) )
  is_production = abap_true ).

DATA(ideal_tree) = arborist->get_ideal_tree( ).
DATA(diff)       = arborist->get_diff( ).
DATA(changes)    = diff->get_changes( requested_name ).
```

After `load_actual_tree`, `build_ideal_tree` must clone and transform that loaded tree. It must not silently call `load_actual_tree` again. For backward compatibility, it may load the actual tree only when no current tree has been loaded yet.

## 1. Preserve Complete Manifests on Nodes

### Problem

The current node implementation decomposes a manifest into a small set of fields and later reconstructs only:

- name
- version
- dependencies
- development dependencies
- peer dependencies
- optional dependencies
- bundle dependencies

This loses data required by the installer, including:

- `sapPackage.default`
- `sapPackage.softwareComponent`
- `sapPackage.applicationComponent`
- `sapPackage.abapLanguageVersion`
- `dist.tarball`
- `dist.integrity`
- engine, operating-system, CPU, and database requirements
- deprecation information

It also allows the dependency fields, node version, and underlying manifest to drift apart.

### Required change

Store the complete `/apmg/if_apm_types=>ty_manifest` on every Arborist node.

- Registry-backed ideal nodes must contain the exact registry manifest for their resolved version.
- Actual installed nodes may be initialized by converting their local `ty_package_json` into `ty_manifest`; registry-only fields such as `dist` will be initial for actual nodes.
- `get_manifest` must return the complete stored manifest.
- `update_manifest` must replace the complete manifest and synchronize every projected public field, including `name`, `version`, dependency collections, and maximum satisfying version where appropriate.
- Tree cloning must copy the complete manifest, the installed flag, and SAP package assignment.
- A clone must not share mutable manifest or edge state with its source tree.

The node's `package` field continues to mean the SAP development class where an actual package is installed. It should remain initial for a newly resolved ideal node. The apm preview collects the target SAP package separately; Arborist must not invent or apply that assignment.

### SAP package default

The preview must be able to obtain the suggested SAP package with:

```abap
DATA(default_package) = ideal_node->get_manifest( )-sap_package-default.
```

An empty manifest default is valid. In that case the preview will require the user to enter a value.

## 2. Resolve Exact Versions Before Building Dependencies

### Problem

The current implementation may initially fetch the `latest` manifest for a missing dependency, discover later that another version satisfies all incoming ranges, and only change `max_satisfying_version`. Its dependency edges still describe the initially fetched manifest rather than the selected target version.

This can produce a diff that installs the correct package version but omits, adds, or versions its transitive dependencies incorrectly.

### Required invariant

For every node in the ideal tree:

```text
node version
  = node target version
  = stored manifest version
  = the version whose dependencies produced node.edges_out
```

### Resolution algorithm

Build the ideal tree to a fixed point:

1. Clone the loaded actual tree.
2. Apply explicit removals.
3. For every explicit addition, fetch its exact requested manifest and add an uninstalled node.
4. Build dependency edges from the manifests currently attached to nodes.
5. Collect all incoming version specifications for each dependency name.
6. Fetch the available versions and select the maximum version satisfying all mandatory incoming specifications.
7. If the selected version differs from the node's stored manifest version:
   - fetch the exact manifest for the selected version;
   - replace the node manifest;
   - rebuild its outgoing edges.
8. Add nodes for newly discovered dependencies using their selected exact manifests.
9. Repeat edge construction and version resolution until no node, selected version, or dependency edge changes.
10. Stop with an error if the graph cannot stabilize within the configured safety limit.

Do not treat an arbitrary `latest` manifest as the dependency definition for a different resolved version.

### Version conflicts

The ABAP package model has one global installed version per registry package name. If no single version satisfies all mandatory incoming ranges, Arborist must:

- leave the ideal tree non-executable;
- add a structured error containing the package name and conflicting ranges; and
- cause planning to fail before an install preview can be confirmed.

Do not silently retain an installed version, select an arbitrary version, or downgrade the conflict to a warning.

## 3. Dependency-Type Semantics

Arborist must apply dependency categories consistently when building the ideal tree.

### Production dependencies

Normal `dependencies` are included recursively.

### Development dependencies

Include `devDependencies` only when `is_production = abap_false`.

The public API and the apm consumer must pass this option explicitly. Avoid different defaults between the Arborist interface and consuming command.

### Optional dependencies

Attempt to resolve optional dependencies recursively. A missing, inaccessible, incompatible, or unsatisfiable optional dependency should be represented as a warning and omitted from the executable changes. It must not make a valid installation fail.

An optional dependency that is successfully resolved must otherwise behave like a normal dependency.

### Peer dependencies

Peer dependencies must be satisfied by a package already present in the actual or resulting ideal global tree. Arborist must not automatically create an `ADD` action for a missing peer dependency unless the project explicitly changes this policy.

A missing or incompatible peer dependency is a planning error.

### Bundled dependencies

`bundleDependencies` identify dependencies shipped inside the parent package artifact.

When `with_bundle_dependencies = abap_false`:

- do not add independent ideal-tree nodes for bundled dependency names solely because they also appear in `dependencies`;
- do not emit separate `ADD`, `CHANGE`, or `REMOVE` actions for those bundled copies.

When `with_bundle_dependencies = abap_true`, include them according to the explicit bundle-inspection use case.

The `with_bundle_dependencies` constructor/factory option must have observable behavior; it must not remain an unused flag.

## 4. Actual-Tree and Ideal-Tree Lifecycle

### Fresh instances

`cl_apm_arborist=>factory` must return a fresh production instance for each request so that registry URL, production mode, logs, and tree state cannot leak between screens or installations.

If static injection is retained for tests, separate the injected mock from production instance storage:

- return the injected mock when one is configured;
- otherwise create a new instance using the current factory parameters;
- provide a supported way for tests to clear the injected mock.

Do not cache the first production instance indefinitely while ignoring later registry arguments.

### Loading the actual tree

`load_actual_tree` must:

- read all non-bundled installed packages from apm persistence;
- retain their actual SAP package names;
- load their local package manifests;
- construct edges using the chosen dependency-type policy;
- distinguish installed nodes from registry-only nodes;
- clear previous logs and actual/ideal state for an explicitly new load; and
- return or expose a deterministic node collection.

Registry-only nodes discovered while diagnosing missing actual dependencies must not be marked as installed.

### Building the ideal tree

`build_ideal_tree` must:

- require or lazily establish a current tree;
- clone rather than mutate the actual tree;
- apply additions and removals only to the clone;
- resolve exact manifests and dependencies to a fixed point;
- preserve the original actual tree for later diff calculation; and
- replace any previous ideal tree produced by the same instance.

Calling `get_current_tree` after ideal-tree construction must still return the original actual state.

## 5. Diff Contract

The diff is the execution contract passed to the apm install command. Its results must therefore be deterministic and complete.

### Action meanings

- `ADD`: no actual node exists and an ideal node exists.
- `REMOVE`: an actual node exists and no ideal node exists.
- `CHANGE`: both nodes exist, but their exact manifest versions differ.
- Initial action: both nodes exist at the same exact version.

Changes in SAP package assignment are not an Arborist `CHANGE`; target SAP packages for new nodes are supplied later by the apm preview.

### Required node data

- `ADD`: `get_actual` is unbound; `get_ideal` contains the complete exact registry manifest.
- `REMOVE`: `get_actual` contains the installed version and SAP package; `get_ideal` is unbound.
- `CHANGE`: both nodes are bound; the actual node contains its installed SAP package and the ideal node contains the complete target registry manifest.

### Change enumeration

`get_changes( root_name )` must return every changed node reachable from the requested root in either the actual or ideal dependency graph.

It must:

- include the requested root when it changes;
- include transitive additions, changes, and removals;
- return each registry package name at most once;
- remain safe for circular dependency graphs;
- use deterministic name ordering for equal depths; and
- document its ordering guarantee.

The preferred general ordering is deepest dependency first because the apm command installs dependencies before dependents. If removal execution requires the reverse order, the command will reverse or regroup the returned removal subset; Arborist should not mix mutation policy into diff calculation.

### Shared dependencies

Removing or changing one root must not remove a dependency still required by another ideal-tree root. Exclusive-dependency pruning must evaluate incoming edges from the complete ideal global graph, not only the requested package branch.

## 6. Structured Planning Diagnostics

Retain the existing log, but ensure the consumer can reliably distinguish executable plans from non-executable ones.

At minimum, diagnostics should include:

- severity (`INFO`, `WARNING`, or `ERROR`);
- package name;
- requested or selected version;
- dependency specification where applicable; and
- a stable machine-readable error category.

Required error categories include:

- requested version not found;
- no version satisfies all required ranges;
- missing or incompatible peer dependency;
- registry manifest unavailable;
- circular resolution that cannot stabilize; and
- maximum resolution depth or iteration limit reached before stabilization.

Depth and iteration limits must not yield a seemingly valid partial plan. If a safety limit prevents a complete ideal tree, planning must be marked non-executable.

Expose either:

- `is_executable( )` plus structured diagnostics; or
- a validation method that raises `/apmg/cx_apm_error` when the ideal tree cannot be executed.

The preview may display warnings, but apm must not execute a diff containing planning errors.

## 7. Compatibility and Public API Changes

Expected API changes include:

- `cl_apm_arborist_node` constructor accepts a complete `ty_manifest`.
- `cl_apm_arborist_node->get_manifest` returns `ty_manifest`.
- `cl_apm_arborist_node->update_manifest` accepts `ty_manifest` and synchronizes the node completely.
- `cl_apm_arborist_tree->add_node` accepts `ty_manifest`.
- `cl_apm_arborist_tree->clone` preserves complete manifests and node state.
- `build_ideal_tree` reuses an explicitly loaded current tree.
- The factory no longer shares mutable production state across calls.
- Planning exposes a clear executable/error result.

If changing `get_manifest` directly would break external consumers, introduce `get_resolved_manifest` returning `ty_manifest`, migrate all Arborist internals and apm to it, and deprecate the lossy accessor. Do not continue reconstructing partial manifests for installation planning.

## 8. Unit-Test Requirements

Add ABAP Unit coverage in the Arborist project for the following cases.

### Manifest preservation

- An exact registry manifest retains `sapPackage.default`.
- Distribution tarball and integrity fields survive node construction and tree cloning.
- Updating a node manifest synchronizes version and all dependency collections.
- Mutating a cloned ideal node does not mutate the actual node.

### Tree lifecycle

- Explicit actual-tree loading followed by ideal-tree building performs one actual-tree load.
- The actual tree remains unchanged after additions and removals are applied to the ideal tree.
- Two factory calls with different registries do not reuse mutable production state.

### Resolution

- A direct package with no dependencies produces one `ADD`.
- Transitive dependencies produce an `ADD` for every independently installed package.
- A range that excludes `latest` selects the maximum satisfying version and uses that version's manifest dependencies.
- Changing a selected version causes edges to be rebuilt until the graph stabilizes.
- Conflicting mandatory ranges make the plan non-executable.
- A compatible installed dependency remains unchanged.
- An incompatible installed dependency produces `CHANGE` with complete actual and ideal nodes.
- A dependency removed by a new package version produces `REMOVE` only when no other root needs it.

### Dependency categories

- Development dependencies are excluded in production mode and included otherwise.
- Resolvable optional dependencies are included.
- Unresolvable optional dependencies produce warnings but no executable action.
- Missing or incompatible peer dependencies make the plan non-executable.
- Bundled dependencies are excluded when `with_bundle_dependencies = abap_false`.
- Bundled dependencies are included when the flag is true.

### Diff behavior

- Root and transitive changes are returned once each.
- Equal-depth ordering is deterministic by name.
- Dependencies appear before dependents.
- Removed nodes remain discoverable through the actual graph.
- Circular graphs terminate and produce stable results or explicit planning errors.

Use injected Pacote/package-json doubles so tests provide packuments and exact manifests without registry network access. Reset every static injection in test teardown to prevent order-dependent tests.

## 9. Acceptance Criteria

The Arborist work is complete when all of the following are true:

- apm can explicitly load actual state, then build ideal state without reloading actual state.
- Adding one requested `name@version` resolves all required transitive packages to exact versions.
- Every ideal `ADD` or `CHANGE` node exposes the complete exact registry manifest.
- `sapPackage.default` is available for every preview row whose manifest defines it.
- The diff contains all and only the packages that must be added, changed, or removed.
- Shared and bundled dependencies are handled according to their documented semantics.
- An incomplete or inconsistent tree cannot be presented as executable.
- Results are deterministic across repeated runs with the same actual state and registry responses.
- Arborist performs no SAP-system mutation.
- All Arborist unit tests and `abaplint` pass.

## Out of Scope for Arborist

The following responsibilities remain in the consuming apm project:

- rendering the Install Preview dialog;
- collecting and validating target SAP package names;
- choosing or creating SAP packages;
- transport selection and authorization checks;
- downloading and verifying tarballs during execution;
- installing, changing, or removing ABAP objects;
- respecting dry-run during execution;
- updating `package.abap.json`, README, and apm persistence; and
- handling partial execution or rollback.

Arborist supplies a deterministic, validated plan. The apm install command owns execution of that plan.
