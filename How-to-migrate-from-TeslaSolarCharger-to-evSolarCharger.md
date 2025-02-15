The same charging logic is used for both TeslaSolarCharger and evSolarCharger, except that evSolarCharger can support OCPP entities.  OCPP support is in beta testing.

To migrate from [TeslaSolarCharger](https://github.com/flashg1/TeslaSolarCharger) to evSolarCharger,

1. Install the [evSolarCharger](https://github.com/flashg1/evSolarCharger) Blueprint.
2. Reuse existing TeslaSolarCharger helpers, but need to create 2 new evSolarCharger helpers, eg.

```
Settings > Devices & Services > Helpers > Create Helper >

Number: MyEV publish car charge limit
Number: MyEV charger minimum current
```

The following are existing helpers for TeslaSolarCharger,
```
Toggle: MyEV set daily car charge limit
Toggle: MyEV secondary power source
Number or template sensor: MyEV power offset
Toggle: MyEV stop charging
```

Please also toggle on "Use Tesla API" in the Blueprint.
