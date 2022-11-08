As of Nov 3 2022, the new version (v2) of InstaCalc is live.

See a list of features: https://instacalc.com/56020


## Changes from v1

### m is meter

* `m` is now `meter` and not million. Use `M` for million
* Unit conversions now store the result type of the calculation. This type is carried along with the variable, and may impact the display:

```
Old behavior:

x = 15 mph in fps  => 22 fps
x => 22 (no type shown)

New behavior:

x = 15 mph in fps  => 22 feet/sec
x => 22 feet/sec (type is shown)
```

Thinking: m (around the globe) is meter. In finance applications, M is usually capitalized.

### Currency symbols (`$`) are included in result display

Previously, $ would round to 2 decimals (x.xx) but not include the symbol. This was confusing, the common case is $ means currency.

```
Old behavior: 
$5/3 = 1.67

New behavior:
$5/3 = $1.67
```

To round a number, use `round(5/3)`. (I'm still thinking of a good inline shorthand, perhaps `##.##`)

Thinking: The least-surprising result for new users is that currency symbols are carried-through. Rounding is possible with `round` or setting calc settings. Using currency for rounding is a mix of purposes.

## To keep using the old version

You don't need to do anything. All old calcs will use the old v1 engine.

## To upgrade your calc

Clone your calc (`calc title > settings gear > clone calc`). The newer version (created on/after Nov 3, 2022) will use the new engine by default. You can then keep or delete the old calc.

## What about embed codes?

Embeds for old calcs will work as before. New calcs will have their own embed codes, which use the new engine.

## Can I just upgrade an old calc in place?

Eventually -- for now, I'm focusing on getting the new version out :).