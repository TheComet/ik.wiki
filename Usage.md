# Overview

The library was designed such that the only visible symbol exported at all is a symbol called ```ik``` (or whatever you set IK_API_NAME to). This is a hierarchical structure that exposes all of the library's functionality through function pointers.

There are three parts to using this library.
  1. Creating and maintaining the tree structure.
  2. Setting up the solver and solving.
  3. Applying the solution back to your own tree structure.

The  tree  is essentially your interface to the  solver.  You  must  copy  the
positions and rotations that need  solving  into the tree, solve, and retrieve
the solutions from the tree again.

## Static Interface

### Initializing the library

Before you can use any part of the library you must initialize it:

```c
if (ik.init() != IK_OK)
    error("Failed to initialize IK");
```

You can call ```init()``` multiple times. The library keeps track of how many times it was initialized. You just have to make sure to de-initialize it the same number of times:

```c
int memory_leaks = ik.deinit();
```

The ```deinit()``` function will return the number of memory leaks if IK_MEMORY_DEBUGGING is enabled. This may or may not be interesting to you. You can also safely ignore the return value. Under normal conditions, "0" should always be returned.

### Logging

The library will generate various log messages (warnings and statistics), which are silenced by default. If you are interested in listening to what the library has to say, you can initialize the log with:

```c
if (ik.init() != IK_OK)
    error("Failed to initialize IK");
if (ik.log.init() != IK_OK)
    error("Failed to initialize IK logging");
```

The library will make an effort to inform you if something is configured wrong, or if you use something in the wrong way, so it is recommended to enable logging at least in debug mode. The messages are written to stdout by default. See the section on callback interfaces to register you own message handler if you want to route the messages elsewhere.

If you want to log your own messages into this message stream, you can do so with the ```message``` function:

```c
ik.log.message("Hello IK log!");
```

Make sure to deinit the log before de-initializing the library. You can of course de-initialize the log without having to de-initialize the IK library as a whole.

```
ik.log.deinit();
ik.deinit();
```

### Build info

You can access information on how the library was built through the ```ik.info``` interface.

```c
const char* v  = ik.info.version();        /* Returns the version string of the library */
int bn         = ik.info.build_number();   /* Returns how many times the library was compiled */
const char* h  = ik.info.host();           /* Returns the name of the host computer that built the library */
const char* d  = ik.info.date();           /* Returns the time the library was built */
const char* ch = ik.info.commit();         /* Returns the commit hash */
const char* cp = ik.info.compiler();       /* Returns the compiler used to build the library */
const char* cm = ik.info.cmake();          /* Returns the exact cmake options used */
const char* a  = ik.info.all();            /* Returns everything above as a single string */
```

### Unit Tests

You can run unit tests through the ```ik.tests``` interface.

```if (ik.tests.run() != IK_OK)
    error("Oh oh, unit tests failed!");
```

Note that the library needs to be built with ```IK_TESTS=ON```. If this is not the case then the ```IK_BUILT_WITHOUT_TESTS``` error code is returned.

## Creating a solver

A quick note on "static/dynamic interfaces": Library-level functions such as
```ik.init()``` or ```ik.message.log()``` are globally accessible and/or store
their state globally. We refer to the interface that exposes these functions as
a "static interface". A lot of the API however requires context before it can
call the correct functions. This is the case with solver, node, effector and
constraint objects, because the functions that act on these objects entirely depend
on which type of solver you end up creating. The node, effector and constraint
interfaces are embedded into the solver object for this reason and these are referred
to as a "dynamic interface".

Confused? Don't worry. You will see what I mean momentarily.

First, let's talk about solvers. As of this writing, there are four algorithms
available, each has a specific use case with pros and cons:
  + **IK\_ONE\_BONE**: As the name implies, this solver rotates bones so they point
    towards a target position. This is useful for things like eyeballs,
    rotating heads, pointing guns in a direction, etc.
  + **IK\_TWO\_BONE**: This solver most likely covers the majority of use cases. It
    solves the two bone IK problem analytically (no iterations) and is very
    fast. This is useful for legs, arms, robotic limbs, anything that has a single
    joint and two bones.
  + **IK\_FABRIK**: An extremely fast general purpose IK solver. Converges very
    quickly (5-20 iterations), works with constraints, supports target
    rotations, supports multiple end effectors. FABRIK is a heuristic algorithm
    meaning it isn't based on any physical model and produces results that can
    "look wrong" on organic creatures. FABRIK is good at making small adjustments,
    such as foot placement to match inclination. It is not a suitable algorithm for
    driving animations on organic creatures.
  + **IK\_MSS**: A mass-spring based solver. Produces excellent looking results for
    organic creatures and is reasonably fast. Supports constraints, target
    rotations, and multiple end effectors. MSS is a mass-distribution-aware
    physically based model. Each joint specifies how "heavy" it is, making heavier
    nodes react slower than lighter nodes to approximate how a real organic joint
    might behave. The IK library provides a method for automatically calculating
    joint masses, however, it is recommended to tweak and set these values manually
    for optimal results.

Once you have chosen which algorithm you want to use, you can create the solver object:

```c
ik_solver_t* solver = ik.solver.create(IK_FABRIK);
```

The solver exposes a  host  of  different  features  which  can be enabled and
disabled according to your requirements.

First and foremost, you  will want to set the maximum number of iterations and
tolerance:

```cpp
solver->max_iterations = 20;
solver->tolerance = 1e-3;
```

FABRIK  converges extremely quickly, you can sometimes get away with just  3-5
iterations. MSS takes longer to converge, approximately 100-1000 iterations.
ONE\_BONE and TWO\_BONE solvers ignore both of these values since they calculate
the result directly.

Depending on your world scale, the tolerance should be set to something that is
approximately a 10th to a 100th the size of the chain being solved. It is a
trade-off between accuracy and solver speed, since the less accurate the result
has to be, the earlier the solver can bail.

The solver also has a set of flags you can enable or disable. These flags are:
  + **IK\_ENABLE\_CONSTRAINTS**: Due to performance reasons, constraint support is disabled by default. If you plan on using constraints you will want to enable this.
  + **IK\_ENABLE\_TARGET\_ROTATIONS**: When enabled, the effectors will try to match the target rotation (specified by ```effector->target_rotation```) as well as the target position. When disabled, the solver will only try to reach the target's position.
  + **IK\_ENABLE\_JOINT\_ROTATIONS**: (Enabled by default) Required for skinned models. When enabled, solvers that work entirely with positions (FABRIK, MSS) will calculate the correct joint rotations as a post processing step. When disabled, these solvers will only calculate positions and ```node->rotation``` will be left untouched. Solvers that require joint rotations will calculate them anyway (ONE\_BONE, TWO\_BONE, CCD).

You can enable or disable features at any point by setting or clearing the flag:

```c
solver->flags |= IK_ENABLE_CONSTRAINTS;  /* We want constraint support */
solver->flags &= ~IK_ENABLE_TARGET_ROTATIONS;  /* We don't want to match the effector's target rotation */
```

With the solver created, you now have access to the ```solver->node```,
```solver->effector``` and ```solver->constraint``` interfaces, which are all
structures containing function pointers to the appropriate object types.

## Nodes

The library provides a leightweight interface  for  building and maintaining a
tree structure. Each node in the tree stores various  information, such as the
current transform or effector target information and chain length.  The result
data is also written to this tree and can be retrieved.

(see [node.h](https://github.com/TheComet/ik/blob/master/ik/include/public/ik/node.h) for more info)

Creating  a  tree  is  quite  straight forward. Every node requires  a  unique
identifier within the  tree  structure.  This  is passed as an argument during
creation and should not be changed thereafter.

```c
struct ik_node_t* tree = solver->node->create(0);
struct ik_node_t* node = solver->node->create(1);
solver->node->add_child(tree, node);
```

Or shorter:

```c
struct ik_node_t* tree = solver->node->create(0);
struct ik_node_t* node = solver->node->create_child(1, tree);
```

You  can  remove  nodes with the  function  ```solver->node->destroy()```.  You  can
retrieve node objects by uid with ```solver->node->find_child()```

Node positions are specified in **local space** and can be changed at any point:

```c
node->position = ik_vec3(0, 1, 0);
node->rotation = ik_quat(1, 0, 0, 0);
```

Note however that if you change the position and the distance to the previous
node changes, you will have to call ```ik.solver.calculate_segment_lengths()```
once to update the internal distances.

You may need to store user specific data per node:

```c
node->user_data = some_user_specific_structure;
```

so you can then retrieve it later on when applying the solved results back to your scene.

You will need to mirror the same structure  present  in your project (assuming
your project is using a scene graph or something similar). Whether you do this
continuously or whether you rebuild the whole tree from scratch before solving
when relevant parts of your  scene  graph  become  "dirty"  is  up to you. The
former approach is recommended  if  your  scene  graph is expected to change a
lot. The  latter  is  of  course  easier  to  implement.

Important: Whenever you change the tree in any way you need to call
```ik.solver.rebuild()``` to update internal structures. Failing to do so will
result in segfaults.

## Effectors

Effectors are used to  set  the  target  position  and  rotation  of  a  node.

[[images/effector_node.png]]

In order to mark a node as an effector, you must create and attach an effector
object  using  ```solver->effector->create()``` and ```solver->effector->attach()```.

```cpp
struct ik_effector_t* effector = solver->effector->create();
solver->effector->attach(effector, node);
```

The  most  important  fields  that  can  be  to  set  on  the  effector   are:

```cpp
effector->chain_length = 3; /* how many parent segments should be affected */
effector->target_position = getMyTargetPosition();
effector->target_rotation = getMyTargetRotation();
```

A chain length of  1  means  a  single segment or "bone" is affected. Arms and
legs  typically  use  a value of 2.  The  default  value  is  0,  which  means
all nodes right down to the root  node are affected. **Note that you must call
```ik.solver.rebuild()```  after  chainging the chain length** (more info
later).

The target position and rotation  is  set  in  global  space, where the target
position  is a 3-dimensional vector type and the  rotation  is  a  quaternion.

Effectors have a  ```weight``` parameter (ranges from 0-1) indicating how much
influence it has on the tree to  be  solved.  You  can  make  use  of  this to
smoothly transition in and out of IK solutions.

```cpp
effector->weight = splineFunction();
```

[[images/effector_weight.gif]]

You may have noticed that the weight causes  a  linear  interpolation  of  the
target position. This can look bad  on  organic creatures, especially when the
solved tree is far apart from  the  initial  tree. You might consider enabling
nlerping,  which  causes  the weight to rotate around the next  subbase  joint
(using  nlerping).  This   feature   can  be  enabled  by  setting  the  flag:

```cpp
effector->flags |= EFFECTOR_WEIGHT_NLERP;
```

Here you can see two transition results, with and without nlerping enabled.

[[images/with_nlerp.gif]] [[images/without_nlerp.gif]]

## Invoking the solver

A typical solver  invokation  might look like this:

```cpp
static void apply_nodes_to_scene(struct ik_node_t* ikNode)
{
    MyGameNode* node = (MyGameNode*)ikNode->user_data;
    node->SetLocalPosition(ikNode->position);
    node->SetLocalRotation(ikNode->rotation);
}
void MyGame::Solve() 
{
    if (tree_was_modified_in_some_way())
        ik.solver.rebuild(solver);

    if (distances_between_nodes_changed())
        ik.solver.update_distances(solver);

    ik.solver.solve(solver);
    ik.solver.iterate_affected_nodes(solver, apply_nodes_to_scene);
}
```

Where ```tree_was_modified_in_some_way()``` returns true whenever any of the following actions occur:
  + Setting the solver's tree (ik.solver.set_tree())
  + Adding or removing nodes from the tree
  + Adding or removing effectors from the tree
  + Adding or removing constraints from the tree
  + Changing effector->chain_length
  + Changing the constraint type

If you have translational movements in your animation, that is, if the
distances between nodes change from frame to frame, you need to call
```ik.solver.update_distances()``` every time that happens. Note however that ```ik.solver.rebuild()```
already calls this function.

The function ```apply_nodes_to_scene()``` is passed to
```ik.solver.iterate_affected_nodes()``` as a callback function, which will be
called for every node in the tree breadth first. It is assumed that
```node->user_data``` was previously initialized with a pointer to a
```MyGameNode``` object. This is the mechanism with which to copy data from the
ik library's tree to your game's tree.

If you were to execute the code above, you would obtain  a more "continuous" solution of
the IK problem where each calculation uses the previous solution as a base for
the next solution, because this library calculates the positions and rotations in-place. Here is an example of what it might look like:

[[images/without_reset.gif]]

A lot of the time you may want to reset the tree to its  "initial  pose"  (the
positions and rotations that existed before the  last solve). In order to do this, the library provides two functions: ```solver->node->duplicate()``` and ```solver->node->copy_tree_from()```.
```cpp
static void apply_nodes_to_scene(struct ik_node_t* ikNode)
{
    MyGameNode* node = (MyGameNode*)ikNode->user_data;
    node->SetLocalPosition(ikNode->position);
    node->SetLocalRotation(ikNode->rotation);
}
void MyGame::Solve() 
{
    if (tree_was_modified_in_some_way())
    {
        solver->node->destroy(originalTree_);
        originalTree_ = solver->node->duplicate(solver->tree);
        ik.solver.rebuild(solver);
    }

    solver->node->copy_data(solver->tree, originalTree_);
    ik.solver.solve(solver);
    ik.solver.iterate_affected_nodes(solver, apply_nodes_to_scene);
}
```

Here we are initializing all positions and rotations in the solver's tree with the positions and rotations stored in our "backup" tree, which was created earlier.

The  result  now  looks much different. Rather than a continuous solution, the
calculation is  performed on the initial pose every time, causing the chain to
have  a  tendency  to  snap  back   into   its   original  pose  if  possible:

[[images/with_reset.gif]]

This  is  typically the desired mode of  operation  for  animated  characters: You should apply the current pose to your skeleton, then you should copy those positions and rotations into the solver's tree, solve, and copy them back again into the skeleton. Here's what that might look like:

```c
static void apply_nodes_to_scene(struct ik_node_t* ikNode)
{
    MyGameNode* node = (MyGameNode*)ikNode->user_data;
    node->SetLocalPosition(ikNode->position);
    node->SetLocalRotation(ikNode->rotation);
}
static void apply_nodes_to_scene(struct ik_node_t* ikNode)
{
    MyGameNode* node = (MyGameNode*)ikNode->user_data;
    ikNode->position = node->GetLocalPosition();
    ikNode->rotation = node->GetLocalRotation();
}
void MyGame::Solve() 
{
    if (tree_was_modified_in_some_way())
        ik.solver.rebuild(solver);

    ik.solver.iterate_affected_nodes(solver, apply_scene_to_nodes);
    ik.solver.solve(solver);
    ik.solver.iterate_affected_nodes(solver, apply_nodes_to_scene);
}
```

There are some  flags  that should be set depending on your needs. By default,
the  solver  will  not calculate final rotations. This is undesired if you are
solving IK for a skinned character for example. To fix this, you  must add the
following flag.

```cpp
solver->flags |= SOLVER_CALCULATE_FINAL_ROTATIONS;
```

The result with and without final rotations:

[[images/with_final_rotations.gif]] [[images/without_final_rotations.gif]]

By default the solver will also disregard  target  rotations (which can be set
via ```effector->target_rotation```).  This  can  be  enabled  by  setting the
following flag:

```cpp
solver->flags |= SOLVER_CALCULATE_TARGET_ROTATIONS;
```

The result:

[[images/target_rotations.gif]]

## Reading and writing positions

How do you get data into and  out  of the tree? ```ik_solver_iterate_tree()```
is your answer.

```cpp
/* Writes transforms from an external project into the solver's tree */
void write_transforms_callback(struct ik_node_t* ik_node)
{
    MyAwesomeNode* node = (MyAwesomeNode*)ik_node->user_data;
    ik_node->initial_position = node->getPosition();
    ik_node->initial_rotation = node->getRotation();
}

/* Reads solved transforms from the solver's tree to our external project */
void read_solved_data_callback(struct ik_node_t* ik_node)
{
    MyAwesomeNode* node = (MyAwesomeNode*)ik_node->user_data;
    node->setPosition(ik_node->position);
    node->setRotation(ik_node->rotation);
}
```

This code  assumes  we  have a scene graph composed of ```MyAwesomeNode``` C++
objects.  During tree mirroring, we make sure to  store  the  pointer  to  the
corresponding C++ node into ```ik_node->user_data```  so  it  can be retrieved
later in the callback functions.

```cpp
for (every node in my scene graph)
{
    struct node_t* ik_node = ik_node_create(myNode->getUID());
    ik_node->user_data = myNode; /* important for callbacks */
    /* ..... */
}
```

Now it is a simple matter  of  calling  ```ik_solver_iterate_tree()```  at the
appropriate times.

```cpp
if (tree_was_modified_in_some_way())
    ik_solver_rebuild_data(solver);

/* 
 * Copy transforms from our tree into IK tree. Note that this step is only
 * necessary if the initial pose has changed in some way (e.g. an animated
 * object).
 */
solver->iterate_node = write_transforms_callback;
ik_solver_iterate_tree(solver);

ik_solver_reset_solved_data(solver);
ik_solver_solve(solver);

/* copy results from IK tree back into our scene graph */
solver->iterate_node = read_solved_data_callback;
ik_solver_iterate_tree(solver);

```

## Optimisation?

The attentive readers might have noticed  the  unnecessary  copies  being made
here. Why copy the updated initial pose into the tree's initial slots and then
copy   those    transforms    into    the    current   transform   slots   via
```ik_solver_reset_solved_data()```?  We could instead modify the callback  to
write   the    update    initial   pose   into   ```ik_node->position```   and
```ik_node->rotation```  and skip calling  ```ik_solver_reset_solved_data()```
entirely!

```cpp
/* Writes transforms from an external project into the solver's tree */
void write_transforms_callback(struct ik_node_t* ik_node)
{
    MyAwesomeNode* node = (MyAwesomeNode*)ik_node->user_data;
    /*ik_node->initial_position = node->getPosition();*/
    /*ik_node->initial_rotation = node->getRotation();*/
    ik_node->position = node->getPosition();
    ik_node->rotation = node->getRotation();
}
```

Then:

```cpp
if (tree_was_modified_in_some_way())
    ik_solver_rebuild_data(solver);

/* copy transforms from our scene graph directly into current transforms */
solver->iterate_node = write_transforms_callback;
ik_solver_iterate_tree(solver);

ik_solver_solve(solver);

/* copy results from IK tree back into our scene graph */
solver->iterate_node = read_solved_data_callback;
ik_solver_iterate_tree(solver);

```

## Global and Local Space

The solver needs  to  work  in  global  space.  If  you  require  the  current
transforms  to  be in local space instead of global space, there are two  node
functions that allow you to go to and from local space.

```cpp
ik_solver_solve(solver);

/* want to apply results in local space instead of in global */
ik_node_global_to_local(solver->tree);
ik_solver_iterate_tree(solver);
ik_node_local_to_global(solver->tree); /* required for the next sover invokation */
```
