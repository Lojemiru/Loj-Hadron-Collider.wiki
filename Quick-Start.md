TODO: Images

So, you just want to get rolling with some quick and easy pixel-perfect collisions? This Quick Start guide will walk you through setting up basic collisions for a player object.

Create a new GameMaker Studio 2.3 project file and create two new objects. We'll name the first `obj_solid` and assign it a 16x16 sprite with the origin set to "Top Left." This will be our example collision object. We'll name the second `obj_player` and give it an 8x28 sprite with the origin set to "Bottom Centre."

Open `obj_player` and add a Create and Step event.

`lhc_init()` needs to be called in the Create event of every object you want to use LHC collisions in to initialize the system. `lhc_add(object, function)` sets a function that should be run when the LHC detects a collision with the specified object, and should generally only be used in the Create event. Add the following code to the Create event:

```gml
/// CREATE

// Create movement variables.
xVel = 0;
yVel = 0;
onGround = false;

// Initialize the LHC for this object.
lhc_init();

// Add collision with obj_solid.
lhc_add(obj_solid, function() {
    // Check for horizontal collision.
    if (lhc_collision_horizontal()) {
        // Stop further x-axis movement this step AND stop our x velocity.
        lhc_stop_x();
        xVel = 0;
    }

    // Check for vertical collision.
    if (lhc_collision_vertical()) {
        // Stop further y-axis movement this step AND stop our y velocity.
        lhc_stop_y();
        yVel = 0;
    }
});
```

`lhc_collision_*` functions return the direction of the current collision - up, down, left, right, horizontal (left OR right), and vertical (up OR down). `lhc_stop_*` functions will stop movement for the current step at the point of collision. They do NOT reset your x/yVel variables, as those are not controlled by the LHC; take care to handle them manually as necessary. (Here, we set them to 0 when we're colliding in their direction to stop the player from "sticking" to the colliding `obj_solid`.) These functions are **collision-event only** and will result in undefined behavior if called outside of an LHC collision event. `lhc_colliding()` is another collision-event only function that returns the colliding instance.

In the Step event, we merely need to call `lhc_move(xVel, yVel)` to move and run our collision events! Add the following code to the Step event:

```gml
/// STEP

// Get keyboard input for left/right movement.
xVel = (keyboard_check(vk_right) - keyboard_check(vk_left)) * 2.2;

// These two lines handle jumping and gravity.
// Don't pay too much attention to them, this isn't the point of the example!
onGround = place_meeting(x, y + 2, obj_solid);
yVel =+ (onGround * keyboard_check(vk_up) * 7) - 0.5;

// Move using the LHC.
lhc_move(xVel, yVel);
```

I've added some additional code here to actually give our player the ability to run and jump. You don't need to pay too much attention to it; your input code can be anything you like so long as you feed the x and y velocities into the LHC with `lhc_move(xVel, yVel)`.

Open `Room1` (you may set your room size to whatever you please, but I chose 256x144 to keep things simple) and drag `obj_solid` from the asset tree into the room three times, stretching one to cover the floor and the other two to cover the left and right sides of the room. You can add a few extras as test platforms, if you like. Next, drag `obj_player` into the middle of the room. It should now look something like this:

Hit the Run (F5) button to run the game, and use the arrow keys to make our player object run around. Congrats, you've set up basic collisions! Let's try something a little more funky to spice things up.

The LHC provides a few basic collision behaviors (currently only one type is implemented, but more are planned) for quick implementation of simple behaviors. Let's use one to try out multiple collisions: `lhc_behavior_push_horizontal`.

First, let's create a new object. Name it `obj_pushblock` and set its parent to `obj_solid`. Assign it a 16x16 sprite, and place it on the floor in `Room1` to the side of `obj_player`.

Back in `obj_player`'s Create event, add the following block of code **above** the collision event for `obj_solid`. I'll explain why it needs to be above the `obj_solid` collision event later.

```gml
lhc_add(obj_pushblock, lhc_behavior_push_horizontal);
```

Build the game again, and walk into the pushblock. Unlike most things I program, it does exactly as we'd expect! ...aside from it being able to be pushed into walls, but we'll save that for another day.

Now let's try something slightly different to illustrate an important concept of the LHC. Move the line we just added to be **after** the collision event for `obj_solid`, build the game, and try to push the pushblock again.

Why can't we push the block anymore? Because the LHC has built-in **collision event priority**. Collision events are evaluated in the order they are defined. When we put the collision with `obj_pushblock` first, we check and run its collision (pushing) before we check and run the collision with its parent, `obj_solid` (stopping the player). Since we inverted that, we stop movement before we can check to push the pushblock!

Armed with this knowledge, you should be set for basic use of the LHC and have a good starting point for understanding the rest of the collision functions.