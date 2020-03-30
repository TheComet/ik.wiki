# Overview

The general idea to using this library can be summarized into three steps:
  1. **Problem definition:** Create a tree, assign algorithms/effectors/etc. to the tree, and call ```ik_solver_build()```.
  2. **Solving:** Copy positions/rotations into the tree and call ```ik_solver_solve()```.
  3. **Retrieve:** Copy the new positions/rotations back out of the tree.

Step 1. usually only has to be performed once. Steps 2. and 3. can be repeated over and over for every frame. If the structure of the tree changes, however, you will have to repeat parts of Step 1.

## Initializing the library

Before you can use any part of the library you must initialize it:

```c
if (ik_init() != 0)
    error("Failed to initialize IK");
```

You can call ```ik_init()``` multiple times. The library keeps track of how many times it was initialized. Notice however that if ```ik_init()``` fails, you should skip the corresponding call to ```ik_deinit()```.

```c
int memory_leaks = ik_deinit();
```

If you called ```ik_init()``` more than once, then the "last" call to ```ik_deinit()``` is the one that will deinit the library. It returns the number of memory leaks if ```IK_MEMORY_DEBUGGING=ON```. This may or may not be interesting to you and it is safe to ignore the return value. If ```IK_MEMORY_DEBUGGING=OFF``` then 0 is returned.

## Logging

The library will generate various log messages (warnings and statistics), which are silenced by default. If you are interested in listening to what the library has to say, you can initialize the log with:

```c
if (ik_log_init() != 0)
    error("Failed to initialize IK logging");
```

Make sure to deinit the log when you're done with it (```ik_deinit()``` does not deinit the log):
```c
/* Done with logging */
ik_log_deinit();
```

Also note that you can call ```ik_log_init()``` multiple times and it will keep track of the number of times you called it, just like with ```ik_init()```.

The library will make an effort to inform you if something is configured wrong, or if you use something in the wrong way, so it is recommended to enable logging at least in debug mode. The messages are written to stderr by default. It is possible to redirect the log messages by registering a callback:

```c
void my_log_callback(ik_log_severity severity, const char* msg, void* args) {
    /* process message here */
}

ik_log_set_callback(my_log_callback, my_args);
```

Here, ```my_args``` is stored and passed to your callback function whenever it gets called. You can use this to store the ```this``` pointer to a C++ object, for example.

You can also configure the severity of messages. For debug builds, the severity is set to ```IK_DEBUG``` by default. For release builds, it is set to ```IK_INFO```. Generated messages below the configured severity level are discarded.

```c
ik_log_set_severity(IK_WARNING); /* Only interested in warnings, errors, and fatal messages */
```

## Building a tree

Now to the fun part! I believe in learning by example, so let's look at a 2-bone example:

```c
#include "ik/ik.h"

void main() {
    ik_init();
    ik_log_init();

    /* create a 2-bone structure */
    ik_node* base = ik_node_create(ik_uid(0));
    ik_node* mid = ik_node_create_child(base, ik_uid(1));
    ik_node* tip = ik_node_create_child(mid, ik_uid(2));

    /* attach an end-effector to the tip node */
    ik_effector* e1 = ik_node_create_effector(tip);

    /* attach an algorithm to the base node */
    ik_algorithm* a1 = ik_node_create_algorithm(base, IK_TWO_BONE);
    
    /* Have to take ownership of the base node. Everything else is "borrowed" memory */
    IK_INCREF(base);

    /* Now, create the solver */
    ik_solver* s1 = ik_solver_build(tree);
    IK_INCREF(s1);  /* again, we have to take ownership of the solver */

    /* 
     * Define the positions/rotations of the nodes. We'll keep things simple.
     * The library always assumes everything is in local space, so this will
     * end up looking something like this:
     *
     *         tip <- e1
     *          |
     *         mid
     *          |
     *        base <- a1
     */
    base->position = ik_vec3(0, 0, 0);
    mid->position = ik_vec3(0, 2, 0);
    tip->position = ik_vec3(0, 2, 0);

    /* 
     * Set the target position. This is where the tip node should try and reach to.
     * Also note that this is in local space, relative to where the tip node's
     * position is. In world space, the coordinates are 2, 0, 0, so the tree should
     * end up looking something like this when the solver is done:
     *
     *        mid
     *       /   \
     *    base   tip
     */
    e1->target_position = ik_vec3(2, -2, 0);

    /* 
     * Because we changed node positions *after* we built the solver, it is necessary
     * to update translations. If we had set the node positions first and then called
     * ik_solver_build(), this step would not be necessary.
     *
     * Notice: This only has to be done when the *distances* between nodes change. If
     * you're only updating node rotations, or updating positions in a way where the
     * distance to parent nodes doesn't change, this is not required.
     */
    ik_solver_update_translations(s1);

    /* Great, now solve. This returns the number of effectors that actually reached
     * their target position. In our case, it should be 1. */
    int converged = ik_solver_solve(s1);

    /* Print the positions and see if they are what we expected them to be */
    print_pos("base: ", base->position);
    print_pos("mid: ", mid->position);
    print_pos("tip: ", tip->position);
    print_pos("target: ", e1->target_position);

    /* We are done with the tree and the solver */
    IK_DECREF(base);
    IK_DECREF(s1);

    /* We are done with the library */
    ik_log_deinit();
    ik_deinit();

    return 0;
}
```

Ok, there are some things to talk about here.

```c
ik_node* base = ik_node_create(ik_uid(0));
```

Every node within the tree must be uniquely identifiable. This is achieved by either providing a GUID type, which is just an unsigned integer, or you can provide a pointer to user data, which is used as the GUID instead. You cannot set both at the same time, because internally, the node stores this data as:

```c
union ik_node_user_data {
    void* ptr;
    uintptr_t uid;
};
```

The data can later be accessed again through the node pointer:
```c
printf("Node ID: %d\n", base->user.uid);
```

You may want to store a pointer to some context (e.g. `` this``` pointer to a C++ object) instead of an ID, so the call would look like this instead:
```c
void* ctx = get_context();
ik_node* base = ik_node_create(ik_ptr(ctx));
```


