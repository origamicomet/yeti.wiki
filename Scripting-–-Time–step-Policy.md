### Time-step Policy

#### Application.set_time_step_policy(_time_step_policy_)

Sets the Application's time-step policy to **_time_step_policy_**.

##### Lua

```Lua
my_time_step_policy = ...
Application.set_time_step_policy(my_time_step_policy)
```

#### Application.get_time_step_policy(_time_step_policy_)

Gets the Application's time-step policy.

##### Lua

```Lua
time_step_policy = Application.get_time_step_policy()
```

#### TimeStepPolicy.variable()

Creates a variable time-step policy.  Variable time-step policies simply pass-through the frame's _delta-time_.

##### Lua

```Lua
variable= TimeStepPolicy.variable()
Application.set_time_step_policy(variable)
```

#### TimeStepPolicy.fixed()

Creates a fixed time-step policy.  Fixed time-step policies skip logical updates until the accumulated _delta-times_ reach or exceed a multiple of **_target_**, after which _n_ logical updates are performed where `n = floor(accumulated_delta_times/target)`.

##### Lua

```Lua
fixed = TimeStepPolicy.fixed(1.0/60.0)
Application.set_time_step_policy(fixed)
```

#### TimeStepPolicy.smoothed(_history_, _outliers_)

Creates a smoothed time-step policy.  Smoothed time-step policies smooth fluctuations in frame _delta-times_ by using a running average of n historical frame-times with m of the highest and lowest frame-times being disregarded, where `n=history` and `m=outliers`.  In pseduo-code:

```
history = { ... }
avg = sum(sort(history)[m..(len(history)-m*2)])/(len(history)-m*2)
return lerp(avg, dt, lerp)
```

##### Lua

```Lua
smoothed = TimeStepPolicy.smoothed(11, 2, 0.1)
Application.set_time_step_policy(smoothed)
```

#### TimeStepPolicy.smoothed_with_debt_payback(_history_, _outliers_, _lerp_, _payback_)

Creates a smoothed-with-debt-payback time-step policy.  Smoothed-with-debt-payback time-step policies keep track of their time debt introduced by smoothing and pay it back over **_payback_** frames.

##### Lua

```Lua
-- Pays back time debt over six frames or roughly 100ms at 60fps
smoothed_with_debt_payback = TimeStepPolicy.smoothed_with_debt_payback(11, 2, 0.1, 6)
Application.set_time_step_policy(smoothed_with_debt_payback)
```
