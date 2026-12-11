# Modular Box System (MBS) — Universal Electronics Enclosure

**One enclosure concept, many ESP32 projects.**

When I started exploring 3D printing, I was looking for a universal enclosure for my ESP32 projects. I wanted something simple to use, with maximum access to the electronics inside, rather than a closed box that was difficult to work on. This became my first 3D printing design challenge.

The goal was to create a modular system with removable side panels that can be adapted for cable entries, connectors, controls and ventilation. I also wanted a lid with captive quarter-turn fasteners, so that the screws stay with the lid when it is removed. Inside, a hinged component carrier offers easier access for wiring and folds back into a compact assembly.

I worked towards a parametric design in FreeCAD that lets me choose the height, width and depth to suit each application. As a future challenge, when time allows, I would like to build an online STL generator so that anyone can select their own enclosure dimensions and download the corresponding parts.

## Design highlights

- Removable side panels for maximum access and application-specific openings.
- Lid with captive quarter-turn bayonet-style fasteners.
- Removable internal mounting plate for electronics.
- Hinged component carrier with snap-in pivot sockets and integrated horizontal stops.
- Parametric design intended to support different enclosure sizes.

Designed in Belgium by Wim Bulens using FreeCAD and a Bambu Lab P2S.

## Latest prototype — V0.92

**V0.92 — experimental CAD prototype, not a physically validated print release.**

The downloadable example has nominal exterior dimensions of **80 × 80 × 50 mm (width × depth × height)**. It includes the revised corner supports and hinge stops, four solid removable side panels, the captive-fastener lid, mounting plate and plain hinged carrier. The example uses the default visual-prototype geometry: no honeycomb ribs, no ventilation openings and no optional decorative faceplate. It does not yet include the separately fit-tested MICRO WAGO profile.

Individual STL files are supplied in their intended print orientation, in millimetres. The standard square enclosure uses four copies of each identical side panel and quarter-turn fastener.

## Downloads

| Part | Quantity | Download |
| --- | ---: | --- |
| Base | 1 | [MBS_v092_Base.stl](stl/MBS_v092_Base.stl) |
| Lid | 1 | [MBS_v092_Lid.stl](stl/MBS_v092_Lid.stl) |
| Removable side panel | 4 | [MBS_v092_Side_Panel.stl](stl/MBS_v092_Side_Panel.stl) |
| Captive quarter-turn fastener | 4 | [MBS_v092_Quarter_Turn_Fastener.stl](stl/MBS_v092_Quarter_Turn_Fastener.stl) |
| Internal mounting plate | 1 | [MBS_v092_Mounting_Plate.stl](stl/MBS_v092_Mounting_Plate.stl) |
| Hinged carrier | 1 | [MBS_v092_Hinged_Carrier.stl](stl/MBS_v092_Hinged_Carrier.stl) |

All six binary STL meshes were reopened and checked for closed, solid geometry; each was generated from the V0.92 prototype without modifying its design. Mesh checks are not a substitute for physical fit and print tests.

Before printing, inspect the slicer preview, support requirements, clearances, thin walls and first-layer behaviour. The entire V0.92 assembly, hinge retention and captive fasteners have not yet been physically validated together. This is a mechanical electronics enclosure prototype; it is not a certified electrical enclosure, mains-voltage insulation system, or IP-rated product.

The STL files represent one fixed-size example, not the parametric generator. The editable FreeCAD macro and CAD sources are intentionally kept private.

## Future development

- Validate the complete enclosure with physical prints and repeated assembly.
- Develop panel variants with application-specific cable entries and ventilation.
- Integrate the tested MICRO WAGO mounting profile.
- Extend and validate the hinge interface for larger enclosures and intermediate supports.
- Prototype an online parametric STL generator.

## License

The files are publicly available to download; an explicit reuse / redistribution license for MBS has not yet been specified by the designer.
