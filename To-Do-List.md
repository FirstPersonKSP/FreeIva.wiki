# Roadmap
- [X] Remove experimental (scope creep) features, general cleanup.
- [X] Set gravity forces correctly.
- [X] Fix MeshHatch not working properly.
- [ ] Fix colliders sometimes failing to work.
- [ ] Fix returning to seat.
- [ ] Set up hatches for stock parts.
- [X] Fix errors on setting up multiple instances of the same part.
- [ ] Create colliders for stock parts.
- [ ] Give kerbals legs.
- [ ] Implement jumping.
- [ ] Create depth masks for stock parts.
- [ ] Redo collision setup to be world space instead of IVA space.
* Simplify setup for everything else.
* Allow collision with terrain, non-IVA parts, and hollow parts.
- [ ] Fix IVA crew transfer.
- [ ] Create missing stock IVAs.

# Collider setup
#### 1.25m
- [ ] mk1pod.v2
- [ ] landerCabinSmall
- [ ] stationHub
- [ ] Mark1Cockpit
- [X] Mark2Cockpit - Needs different layer due to camera colliders
- [ ] MK1CrewCabin - Partial
- [X] Mk1FuselageStructural - Required new collision system
- [ ] dockingPortLateral

#### Mk 2
- [ ] mk2Cockpit.Standard - Partial
- [ ] mk2Cockpit.Inline
- [ ] mk2CrewCabin
- [ ] mk2DockingPort
- [ ] mk2CargoBayS - Required new collision system

#### 2.5m
- [X] cupola
- [ ] mk1-3pod
- [X] Large.Crewed.Lab
- [X] crewCabin
- [ ] mk2LanderCabin.v2

#### Mk 3
- [ ] mk3Cockpit.Shuttle - [Mk3 Shuttle Mid-Deck IVA](https://forum.kerbalspaceprogram.com/index.php?/topic/158386-13-mk3-shuttle-mid-deck-iva) is a nice drop in replacement for this. Target that instead?
- [ ] mk3CrewCabin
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

# IVAs
#### 1.25m
- [ ] landerCabinSmall - Needs a hatch prop (smaller than standard size?)
- [ ] stationHub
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