# Amer Karim - Circular Motion Calculator

Circular motion for the Thanawiya physics chapter: centripetal acceleration and force, speed and
period from each other, rpm, banked tracks with and without friction, the conical pendulum and the
minimum speed at the top of a vertical loop. Every number on the page comes from `lib.js`, the file
the test suite runs. `g` is 9.8 throughout, as the curriculum uses.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Circular-Motion-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Circular-Motion-Calculator

## The formulas

```
a = v² / r            F = m v² / r            v = 2πr / T      ω = 2π / T
bank angle:  tan θ = v² / (r g)
with friction:  v = √( r g (tan θ + μ) / (1 − μ tan θ) )
conical pendulum:  T = 2π√(L cos θ / g),  r = L sin θ,  v = √(g L sin θ tan θ),  tension = mg / cos θ
top of a vertical loop:  v min = √(r g)
```

## Worked examples the tests assert

- **2 kg on a 5 m radius in 2 s:** v = **15.7080 m/s**, a = **49.3480 m/s²**, F = **98.6960 N**.
- **Banked track, 20 m/s on a 100 m radius, g = 9.8:** θ = **22.2035°** (tan θ = 400 / 980).
- **Conical pendulum, 1 kg on a 2 m string at 60°:** period **2.0071 s**, radius **1.7321 m**,
  speed **5.4222 m/s**, tension **19.60 N**.
- **Top of a 2 m vertical loop:** the minimum speed is **4.4272 m/s**, which is exactly where a = g.
- **3000 rpm:** **314.1593 rad/s**.

## What the tests also check

- The two routes to the same answer agree: a period and the matching angular velocity give the same
  v, a and F.
- The banked track round-trips: with μ = 0, feeding the computed angle back into the friction formula
  returns the speed you started from, and friction raises the speed the bank can hold.
- The pendulum obeys v² = g r tan θ and tension = mg / cos θ.
- 300 seeded random cases keep F = m v² / r and the period relation.
- Every refusal: zero or negative radius or mass, a non-number, a negative coefficient of friction, a
  pendulum angle outside 0 to 90 degrees. The Arabic messages are asserted too.

This repo needed no bug fix in the library: the suite passed against the shipped code. The page
already shipped a `test.js` with 500 random cases; it is kept and CI runs it alongside the new suite.

## Tests

```bash
npm test          # node --test, 13 groups
node test.js      # the original quick check, 500 random cases
```

## Layout

```
index.html   the page: the six calculators, all maths delegated to lib.js
lib.js       the library (UMD: browser global CircMotionCore, or require in Node)
test/        node:test suite against lib.js
test.js      the original quick check, kept and run in CI
```

## Limits

- Uniform circular motion only: no tangential acceleration, no changing radius.
- Air resistance and rolling friction are not modelled; the friction term on the bank is the
  sideways friction that stops sliding, not rolling resistance.
- The conical pendulum assumes a massless string and a point mass.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).