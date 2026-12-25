# GridPoseBerth

[配布ZIPをダウンロード](./GridPoseBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

An offline authoring tool to reduce the number of MeshLibrary item IDs
actually used by a Godot 3D GridMap. A level designer may have several
rotation-specific entries of the same mesh, with different item-local
mesh, collision and navigation transforms. A visual-only replacement can
move collision shapes or use the wrong navigation layers. This tool adjusts
the cell orientation only when all modeled descriptors agree exactly.

## Quick start
Python 3.10+ standard library; Godot 4.8 installed as godot on PATH for
native verification. No network, account, paid API or external assets.

    python3 gridpose.py examples/00_ModularGallery.json new-plan.json
    python3 native.py run examples/00_ModularGallery.json new-proof

The first command outputs a mathematical candidate. The second generates a
new folder with a case subfolder containing plan.json, receipt.json and
before.tscn / after.tscn. Only a NATIVE_APPROVED receipt is an approved
candidate for its chosen policy. Missing receipt or HOLD is not approval.
No existing input or output directory is overwritten.

Open project.godot in Godot's project manager to inspect the supplied
evidence scenes in the 3D editor. Each scene is self-contained with ordinary
editable GridMap + MeshLibrary built-in synthetic resources. No camera,
gameplay or rendering demo script is attached. Directly opening a scene
outside a project may require copying it into your own Godot project. The
output leaves all library entries available; the optimization reduces the
number of distinct IDs **used by cells**, not the library resource count
or proven draw calls. Input is a declared static JSON model using the
built-in synthetic asset descriptors; it is not an arbitrary external
MeshLibrary, imported mesh or existing scene migration tool.

## Crucial bake policy
The installed Godot 4.8 make_baked_meshes(false) behavior was not equivalent
to get_meshes for nonidentity item mesh transforms. All 50 before/after
samples showed baked triangles corresponding to the cell transform alone
rather than the declared cell * item mesh transform. This is consistent
with the inspected engine source. An otherwise correct unbaked remap can
change that baked geometry. Choose explicitly:

- unbaked_only: preserve actual unbaked mesh transforms, collision poses,
  navigation regions and model-defined resource data. If native baked
  triangle multiset changes, report the change. Scene is saved unbaked;
  do not generate baked mesh/lightmap from a remapped candidate whose
  bake_pair_changed is true without a separate review.
- preserve_native_bake: additionally require exactly the same cell rotation
  as the source; aliases with identical local mesh basis can still merge.
  This conservative restriction preserves the native baked triangle
  multiset in the verified cases. It does not fix a source whose native
  baked mesh was already different from the unbaked mesh. No UV2/lightmap
  generation, lighting or baked UV/material slot verification is included.

ModularGallery: 12 cells, 6→4 used IDs, 7 item and orientation changes.
The two alias families with mismatched shape placement or navigation
layers remain separate, as does the different shadow mode. Its mathematical
and native unbaked witnesses agree, but its baked triangle multiset differs
by 168 entries; explicit unbaked_only is required. BakePreservation:
strict mode merges only equivalent entries with unchanged cell orientation,
while preserving the native baked triangle geometry.

## JSON schema
See examples/*.json. All rotations r are indices 0..23 into gridpose.ROTS,
the sorted proper signed-permutation matrices in row-major order (identity
index is available as gridpose.ID). They are **not** Godot orientation
indices. The native adapter converts exact Basis to Godot's actual
orientation and roundtrips it using both native API calls.

- title: short ASCII ID
- cell_size: 3 integer world sizes 10..32; center: 3 booleans;
  scale: 1..4 meaning cell_scale = scale/2.
- bake_policy: required string as above.
- items: 1..32 records; unique id 0..127; asset 0..2 selects fixed BoxMesh
  in gridpose.MESH; mesh descriptor {r,t}, with t three integers [-8,8]
  meaning quarter-unit local translation. shadow 0 or 1.
- shapes: ordered array of 0..3 box collision entries {kind,tr}.
  kind 0..2 selects fixed BoxShape3D size in gridpose.SHAPE; tr {r,t}.
- nav: null or {kind,tr,layers}, kind 0..1 selects the fixed polygon
  resource in gridpose.NAV, layers mask 1..15.
- cells: 1..256 records {p,item,r,locked}, p distinct integer grid
  coordinates [-20,20] on each axis. locked=true keeps that exact item ID
  and orientation. Items not used by cells are retained.

No negative scale, shear, arbitrary float rotations, imported meshes,
scripts, transforms of the parent scene, cell-varying materials, dynamic
collisions or runtime edits. Asset labels are fixed resource identity
within the model, not a mesh geometry equivalence heuristic.

## Exact model
For each item, denote its mesh local basis M and each local descriptor
(R,t), where all bases are proper orthogonal signed permutations.
Canonicalize every local transform under multiplication by inverse(M)
and include resource kind, shape order, shadow and navigation layers.
Equivalence means all descriptors differ by one common rotation about the
cell's origin. For a candidate item B, old item A and cell basis Q,
the new basis is Q * M_A * inverse(M_B). The unchanged cell position and
uniform scale prefix cancel. Matching mesh pose alone is insufficient.
Strict bake policy extends the key with original mesh basis to keep
cell orientation identical (a sufficient conservative constraint).
A class with protected cell IDs must use exactly those forced IDs in its
minimum-ID solution; otherwise exactly one representative can cover the
class. Select minimum number of used IDs, then number of changed item IDs,
then changed rotations, then lexicographic per-cell item/rotation choices.
Optimality is for this exact declared equivalence and bake policy only.

## Native and independent validation
Independent 24-rotation/point-witness brute enumeration: 540 cases,
155,904 item-rotation trials, 7,303 complete assignments; 218 declared
native fixture cell witnesses. Oracle checks four transformed basis points
for each descriptor, independently of the canonical signature.

Godot 4.8 stable: all 25 synthetic scene pairs approved for their explicit
policies after PackedScene save/reopen. 218 actual get_meshes pairs,
418 native PhysicsServer3D body shape transforms and box dimensions
(queried via collision center hits), 177 isolated NavigationServer3D
region transforms/layers/bounds, 2,616 unbaked mesh triangle witnesses.
Total used item counts 99→65. Shadow modes and asset resources checked on
reopened MeshLibrary. All actual unbaked transforms and shapes/nav receipts
agree. All 6 strict bake policy cases preserved native baked triangles;
15 of the unbaked-only cases changed the native baked triangles (1,560
multiset entries). Two visual-only negative controls isolate collision-only
and navigation-only mismatches and are held. Every scene is saved before
running transient mesh baking and re-opened; archived scene hashes pinned.
No actual GPU imagery, lightmaps, pathfinding results, shape-index IDs,
collision contact order, body RIDs, navigation region RIDs, real-world
project resources or performance tested. Any project using those identities
or baking requires additional review.

    python3 tests/oracle.py
    bash tests/verify_release.sh /path/to/new-proof-folder

All 25 plans/receipts and both scene files are archived. Fresh generated
scene bytes may differ due engine subresource identifiers; archived bytes
are hash-pinned and native semantic witnesses repeated.
MIT original code; Godot separately installed and licensed.
