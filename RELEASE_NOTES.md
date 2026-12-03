# SparkOS V1.0.0

First clean version. Everything that did not survive experiments is gone.

## Removed

```text
spark.S    object model (an_add / an_observe / UQ)
whole.S    S3 whole binding
sensor.S   S4 sensor/actuator rings and safety envelope
unified.S  S4 unified scheduling loop
```

The UQ queue, the whole-binding layer, the sensor rings and the scheduler
were all superseded by the judgment layer, the C/W groups and the generic
sensor interface.

## Kept

```text
judge.S    byte-exact comparison, indexes, gaps, gaps close, record zone
v311.S     reversible negation with reasons, C/W groups, direction domain,
           problem counters, candidate-set prediction
vars.S     single-linkage clustering, largest-gap cut, variables,
           P1/P2 ledger, problem-driven selection
probe.S    motion from signed frame difference; tests that send commands
           through the actuator table and read through the sensor table
sensors.S  generic sensor/actuator tables with null, pattern, uart, track
main.S     sensor loop, actuator demo, then wfi
```

## Boot output

```text
SparkOS V1
V1 JUDGE A=1 N=2 GAP=2 CLOSED=1
S4-X REAFF=1 CYCLE=1 C=1 W=1 D=45,30 PRED=1/1 P1=1 P2=0
V1 LOOP ticks=8 reads=8 units=8 gaps=2 ACT=2
V1 VAR cluster=6 box=96,120 P2=4 P=1011 SPOR=1 EXP=1
V1 done
```

## Limits

Never run on physical hardware. No drivers. The properties printed by the
variable line describe the pattern driver, not a world.
