# Roadmap
- [ ] Fix gravity changing direction for moving vessels.
- [ ] Fix gravity camera orientation changing when jumping or moving up slopes.
- [ ] Fix colliders being one-way (likely caused by double colliders).
- [ ] Fix colliders sometimes failing to work.
- [ ] Fix PropHatch spawning open hatch frames on startup and at the wrong angle.
- [ ] Fix returning to seat.
- [ ] Set up hatches for stock parts.
- [ ] Create colliders for stock parts.
- [ ] Give kerbals legs.
- [ ] Implement jumping. - **In progress**
- [ ] Create depth masks for stock parts.
- [ ] Set up colliders for IVA-less parts. - **In progress**
- [ ] Fix IVA crew transfer.
- [ ] Create missing stock IVAs. - **In progress**
- [ ] Disable camera colliders when in free IVA mode.
- [ ] Create custom stockalike animated hatches.
- [ ] Create depth masks for **all** stock non-IVA parts. This will stop you from e.g. being able to see windows through solid parts that they are far beind.

# Collider setup
#### 1.25m
- [x] mk1pod.v2
- [x] landerCabinSmall
- [ ] stationHub
- [x] Mark1Cockpit
- [X] Mark2Cockpit - Needs different layer due to camera colliders
- [x] MK1CrewCabin - Partial
- [X] Mk1FuselageStructural - Required new collision system
- [ ] dockingPortLateral

#### Mk 2
- [x] mk2Cockpit.Standard - Partial
- [x] mk2Cockpit.Inline
- [ ] mk2CrewCabin
- [ ] mk2DockingPort
- [ ] mk2CargoBayS - Required new collision system

#### 2.5m
- [X] cupola
- [x] mk1-3pod
- [X] Large.Crewed.Lab
- [X] crewCabin
- [x] mk2LanderCabin.v2

#### Mk 3
- [x] mk3Cockpit.Shuttle - [Mk3 Shuttle Mid-Deck IVA](https://forum.kerbalspaceprogram.com/index.php?/topic/158386-13-mk3-shuttle-mid-deck-iva) is a nice drop in replacement for this. Target that instead?
- [x] mk3CrewCabin
- [ ] mk3CargoBay - Required new collision system

# Depth Masks
#### 1.25m
- [ ] mk1pod.v2
- [ ] landerCabinSmall
- [ ] stationHub - New
- [ ] Mark1Cockpit
- [ ] Mark2Cockpit
- [ ] MK1CrewCabin - In progress
- [ ] dockingPortLateral

#### Mk 2
- [ ] mk2Cockpit.Standard
- [ ] mk2Cockpit.Inline
- [ ] mk2CrewCabin
- [ ] mk2DockingPort
- [ ] mk2CargoBayS

#### 2.5m
- [X] cupola
- [ ] mk1-3pod
- [X] Large.Crewed.Lab
- [X] crewCabin
- [ ] mk2LanderCabin.v2

#### Mk 3
- [ ] mk3Cockpit.Shuttle 
- [ ] mk3CrewCabin

#### All other stock parts
- [ ] Todo

# IVAs
#### 1.25m
- [ ] landerCabinSmall - Needs a hatch prop (smaller than standard size?)
- [ ] stationHub - **In progress**
- [X] Mark1Cockpit
- [X] Mark2Cockpit
- [X] MK1CrewCabin
- [X] Mk1FuselageStructural
- [ ] dockingPortLateral

#### Mk 2
- [ ] mk2Cockpit.Standard
- [ ] mk2Cockpit.Inline
- [ ] mk2CrewCabin
- [ ] mk2DockingPort
- [ ] mk2CargoBayS

#### 2.5m
- [ ] cupola
- [ ] mk1-3pod
- [ ] Large.Crewed.Lab
- [ ] crewCabin
- [ ] mk2LanderCabin.v2

#### Mk 3
- [ ] mk3Cockpit.Shuttle
- [ ] mk3CrewCabin
- [ ] mk3CargoBay