# Starship V3 flight validation on KSA 5949

Use the installed build's physical atmosphere and altitude sampler in the prediction loop. In the native flight path, AeroBridge subtracts the matching stock atmosphere contribution before applying the mod's body drag and individual surface forces. A projection using the stock drag cube alone will diverge. Thrust, propellant depletion, contact manifolds and support loads remain native.

## Version 0.6.140 flight checks, 16 December 2026

| Flight | Stage | First thrust (s) | Shutdown (s) | Burn (s) | Held load (N) |
| --- | --- | ---: | ---: | ---: | ---: |
| Suborbital | Super Heavy | 397.737 | 426.942 | 29.205 | 3850962 |
| Orbital | Super Heavy | 398.270 | 427.372 | 29.102 | 3870872 |
| Orbital | Ship | 82059.234 | 82077.106 | 17.872 | 1670825 |

Both launches used the full propellant load. The second suborbital run reached the southern Indian Ocean after about 52 minutes. KSA confirmed ocean contact and reported Sailing. The orbital run used Quick start at LC-39A with automatic tower placement. The flight fixture controlled simulation speed and view changes. HUD estimates are approximate. Results apply to these runs only.

## Acceptance

1. Spawn the unmodified LC-39A stack and start the orbital tower mission. Allow independent guidance on both stages. The flight fixture may change the camera and simulation speed only after start.
2. Measure elapsed simulation time from the first actual main-engine thrust of the landing burn through final shutoff. Include any intervening gaps. Exclude RCS and the preceding boostback or orbital trim.
3. Require two separate shoes in contact, no obstruction, live support constraints and measured load in Retained. Require the booster to reach terrain support and the tower to reset before Ship return. Reject an aborted transfer even if a burn record was already emitted.
4. Require at most 30 seconds for the booster and 20 seconds for Ship after orbit. Watch the approach at 1× for excess translation, hover, rebound and clipping. A preset or core test does not certify a full flight.
5. Verify the suborbital mission separately with booster tower recovery and Ship ocean contact.

## Diagnostics

### Orbital run v06137-auto, 12 December 2026

Full-stack LC-39A launch on KSA 5949. The validation DLL still reported 0.6.135 in its metadata. The release build updates that label to 0.6.137 and omits the test harness. The test binary SHA256 was 4BB2BBB03364D89F46DD714C49309F2ED3125870023A279E10C87E617D39CE6A.

| Stage | First thrust (s) | Shutdown (s) | Elapsed (s) | Bilateral retained load (N) |
| --- | ---: | ---: | ---: | ---: |
| Super Heavy | 400.601 | 430.115 | 29.514 | 3912329 |
| Ship | 82043.186 | 82061.761 | 18.575 | 1641017 |

Both reported independent shoe contacts with no obstruction at retention. The booster was lowered to terrain before the Ship returned. The Ship briefly rose at about 1.3 m/s during final braking. This is one verified orbital flight. Entry guidance is calibrated for the eastbound LC-39A return and may miss on other trajectories. No position correction or synthetic contact was used by the fixture.

### Suborbital run v06138-sub

The 200 t Ship preset used a 32 km staging threshold and a reduced eastward pitch. The booster used the same atmospheric boostback predictor as the orbital flight. First thrust at 305.070 s and shutdown at 330.291 s gave a 25.221 s burn. Bilateral retention at 330.74 s carried 3,689,176 N. KSA recorded Ship ocean contact (Sailing) with vertical speed −1.234 m/s. This splashdown used a longer powered approach than the orbital tower catch.

### Method

Compare the predicted 70 km crossing time and descent rate with the flight trace. Record horizontal error at the 300 m/s handover and just before flip. A change of navigation frame after a divert is not a reduction in tower miss. The entry range fit uses eastbound Earth returns from LC-39A in builds 110, 111, 114, 115, 116, 118, 119 and 120. Its error on those flights is a calibration measure only.

For booster, record speed and position of both the centre of mass and the upper catch shoes. The long lever between them can create apparent alignment while the body is still rotating. Check actual time to arm closure against the remaining descent under braking.
