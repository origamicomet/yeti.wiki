# Time-step Policies

TODO(mike): Overview

## API

### Specifying the time-step policy

TODO(mike): Explain

#### Application.set\_time\_step\_policy(*time\_step\_policy*)

Specifies the application's time-step policy.

##### C

```C
bitbyte_butane_time_step_policy_opts_t opts;
opts.type = BITBYTE_BUTANE_TIME_STEP_POLICY_FIXED;
opts.fixed.delta_time_per_frame = 1.0f/60.0f;
bitbyte_butane_time_step_policy_t *time_step_policy = bitbyte_butane_time_step_policy_create(&opts);
bitbyte_butane_application_set_time_step_policy(app, time_step_policy);
```

##### C++

```C++
bitbyte::Butane::TimeStepPolicy::Options opts;
opts.type = bitbyte::Butane::TimeStepPolicy::Fixed;
opts.fixed.delta_time_per_frame = 1.0f/60.0f;
bitbyte::butane::TimeStepPolicy *time_step_policy = bitbyte::butane::TimeStepPolicy::create(&opts);
app->set_time_step_policy(time_step_policy);
```

##### Lua

```Lua
time_step_policy = TimeStepPolicy.fixed(1.0/60.0)
Application.set_time_step_policy(time_step_policy)
```

#### Application.get\_time\_step\_policy()

Gets the application's time-step policy.

##### C

```C
bitbyte_butane_time_step_policy_t *time_step_policy = bitbyte_butane_application_get_time_step_policy(app, time_step_policy);
```

##### C++

```C++
bitbyte::butane::TimeStepPolicy *time_step_policy = app->get_time_step_policy();
```

##### Lua

```Lua
time_step_policy = Application.get_time_step_policy()
```

### Creating time-step policies

TODO(mike): Explain

#### TimeStepPolicy.variable()

Creates a variable time-step policy. Variable time-step policies simply pass-through the frame's *delta-time*.

##### C

```C
bitbyte_butane_time_step_policy_opts_t opts;
opts.type = BITBYTE_BUTANE_TIME_STEP_POLICY_VARIABLE;
bitbyte_butane_time_step_policy_t *variable = bitbyte_butane_time_step_policy_create(&opts);
```

##### C++

```C++
bitbyte::Butane::TimeStepPolicy::Options opts;
opts.type = bitbyte::Butane::TimeStepPolicy::Variable;
bitbyte::butane::TimeStepPolicy *variable = bitbyte::butane::TimeStepPolicy::create(&opts);
```

##### Lua

```Lua
variable = TimeStepPolicy.variable()
```

#### TimeStepPolicy.fixed()

Creates a fixed time-step policy. Fixed time-step policies skip logical updates until the accumulated *delta-times* reach or exceed a multiple of a specified target, after which *n* logical updates are performed where `n = floor(accumulated_delta_times/target)`.

##### C

```C
bitbyte_butane_time_step_policy_opts_t opts;
opts.type = BITBYTE_BUTANE_TIME_STEP_POLICY_FIXED;
opts.fixed.delta_time_per_frame = 1.0f/60.0f;
bitbyte_butane_time_step_policy_t *fixed = bitbyte_butane_time_step_policy_create(&opts);
```

##### C++

```C++
bitbyte::Butane::TimeStepPolicy::Options opts;
opts.type = bitbyte::Butane::TimeStepPolicy::Fixed;
opts.fixed.delta_time_per_frame = 1.0f/60.0f;
bitbyte::butane::TimeStepPolicy *fixed = bitbyte::butane::TimeStepPolicy::create(&opts);
```

##### Lua

```Lua
fixed = TimeStepPolicy.fixed(1.0/60.0)
```

#### TimeStepPolicy.smoothed(*history*, *outliers*, *inertia*)

Creates a smoothed time-step policy. Smoothed time-step policies smooth fluctuations in frame *delta-times* by using a running average of *n* historical frame-times with *m* of the highest and lowest frame-times being disregarded, where `n=history` and `m=outliers`. In pseduo-code:

```
history = { ... }
avg = sum(sort(history)[m..(len(history)-m*2)])/(len(history)-m*2)
return lerp(avg, dt, intertia)
```

##### C

```C
bitbyte_butane_time_step_policy_opts_t opts;
opts.type = BITBYTE_BUTANE_TIME_STEP_POLICY_SMOOTHED;
opts.smoothed.history = 11;
opts.smoothed.outliers = 2;
opts.smoothed.intertia = 0.1f;
opts.smoothed.payback = 0;
bitbyte_butane_time_step_policy_t *smoothed = bitbyte_butane_time_step_policy_create(&opts);
```

##### C++

```C++
bitbyte::Butane::TimeStepPolicy::Options opts;
opts.type = bitbyte::Butane::TimeStepPolicy::Smoothed;
opts.smoothed.history = 11;
opts.smoothed.outliers = 2;
opts.smoothed.intertia = 0.1f;
opts.smoothed.payback = 0;
bitbyte::butane::TimeStepPolicy *smoothed = bitbyte::butane::TimeStepPolicy::create(&opts);
```

##### Lua

```Lua
smoothed = TimeStepPolicy.smoothed(11, 2, 0.1)
```

#### TimeStepPolicy.smoothed\_with\_debt\_payback(*history*, *outliers*, *inertia*, *payback*)

Creates a smoothed-with-debt-payback time-step policy. Smoothed-with-debt-payback time-step policies keep track of their time debt introduced by smoothing and pay it back over *payback* frames.

##### C

```C
bitbyte_butane_time_step_policy_opts_t opts;
opts.type = BITBYTE_BUTANE_TIME_STEP_POLICY_SMOOTHED;
opts.smoothed.history = 11;
opts.smoothed.outliers = 2;
opts.smoothed.intertia = 0.1f;
opts.smoothed.payback = 6;
bitbyte_butane_time_step_policy_t *smoothed = bitbyte_butane_time_step_policy_create(&opts);
```

##### C++

```C++
bitbyte::Butane::TimeStepPolicy::Options opts;
opts.type = bitbyte::Butane::TimeStepPolicy::Smoothed;
opts.smoothed.history = 11;
opts.smoothed.outliers = 2;
opts.smoothed.intertia = 0.1f;
opts.smoothed.payback = 6;
bitbyte::butane::TimeStepPolicy *smoothed = bitbyte::butane::TimeStepPolicy::create(&opts);
```

##### Lua

```Lua
smoothed = TimeStepPolicy.smoothed_with_debt_payback(11, 2, 0.1, 6)
```
