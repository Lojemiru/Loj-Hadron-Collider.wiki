Collision Event functions provide a robust toolset for behavior on collisions, allowing for simple detection of collision variables and easily controllable stopping behavior.

These functions are only for use in collision event functions. They will result in undefined behavior if called outside of a collision event!

---

# lhc_colliding

Returns the current colliding instance.

**Syntax:**
```gml
lhc_colliding();
```
**Returns:** Real (either an instance ID value or the keyword **noone**)

**Example:**
```gml
lhc_add("IPlayer", function() {
    lhc_colliding().take_damage(60);
});
```

---

# lhc_collision_down

Returns whether or not the current collision is occurring on the bottom of this instance.

**Syntax:**
```gml
lhc_collision_down();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_down()) {
        lhc_stop_y();
        yVel = 0;
    }
});
```

---

# lhc_collision_horizontal

Returns whether or not the current collision is occurring on the left or right of this instance.

**Syntax:**
```gml
lhc_collision_horizontal();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_horizontal()) {
        lhc_stop_x();
        xVel = 0;
    }
});
```

---

# lhc_collision_left

Returns whether or not the current collision is occurring on the left of this instance.

**Syntax:**
```gml
lhc_collision_left();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_left()) {
        lhc_stop_x();
        xVel = 0;
    }
});
```

---

# lhc_collision_right

Returns whether or not the current collision is occurring on the right of this instance.

**Syntax:**
```gml
lhc_collision_right();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_right()) {
        lhc_stop_x();
        xVel = 0;
    }
});
```

---

# lhc_collision_static

Returns whether or not the current collision is occurring as a static collision (i.e. directionless/detected while not moving).

**Syntax:**
```gml
lhc_collision_static();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_static()) {
        // Pretend there's code here to move the object out of the solid or something
    }
});
```

---

# lhc_collision_up

Returns whether or not the current collision is occurring on the top of this instance.

**Syntax:**
```gml
lhc_collision_up();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_up()) {
        lhc_stop_y();
        yVel = 0;
    }
});
```

---

# lhc_collision_vertical

Returns whether or not the current collision is occurring on the top or bottom of this instance.

**Syntax:**
```gml
lhc_collision_vertical();
```
**Returns:** Boolean

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_vertical()) {
        lhc_stop_y();
        yVel = 0;
    }
});
```

---

# lhc_get_vel_x

Returns the integer-rounded x-axis velocity for this movement step.

**Syntax:**
```gml
lhc_get_vel_x();
```
**Returns:** Integer

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_horizontal()) {
        lhc_stop_x();
        x -= lhc_get_vel_x();
        xVel = -xVel;
    }
});
```

---

# lhc_get_vel_y

Returns the integer-rounded y-axis velocity for this movement step.

**Syntax:**
```gml
lhc_get_vel_y();
```
**Returns:** Integer

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_vertical()) {
        lhc_stop_y();
        y -= lhc_get_vel_y();
        yVel = -yVel;
    }
});
```

---

# lhc_stop

Stops all further movement during this step. Worth noting is that this function does **not** control your input velocity variables for `lhc_move`; you must define their values yourself.

**Syntax:**
```gml
lhc_stop();
```
**Returns:** N/A

**Example:**
```gml
lhc_add("ISolid", function() {
    lhc_stop();
    xVel = 0;
    yVel = 0;
});
```

---

# lhc_stop_x

Stops all further x-axis movement during this step. Worth noting is that this function does **not** control your input x velocity variable for `lhc_move`; you must define its value yourself.

**Syntax:**
```gml
lhc_stop_x();
```
**Returns:** N/A

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_horizontal()) {
        lhc_stop_x();
        xVel = 0;
    }
});
```

---

# lhc_stop_y

Stops all further y-axis movement during this step. Worth noting is that this function does **not** control your input y velocity variable for `lhc_move`; you must define its value yourself.

**Syntax:**
```gml
lhc_stop_y();
```
**Returns:** N/A

**Example:**
```gml
lhc_add("ISolid", function() {
    if (lhc_collision_vertical()) {
        lhc_stop_y();
        yVel = 0;
    }
});
```