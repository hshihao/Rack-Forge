# Rack-Forge

**A free, browser-based rack planning and infrastructure design tool.**

Rack-Forge helps infrastructure architects, engineers, data centre teams, and IT operators build rack elevations, organize equipment across multiple facilities, and estimate space, power, and weight—without requiring a server or subscription.

**Free to use. Free to share. Free to distribute.** Optional paid support, customization, and enhanced features are available on request.

## Features

- **Multiple data centres:** Define your own sites, locations, and operators; assign racks to each site.
- **Flexible rack sizes:** Design 42U, 45U, 47U, 48U, 50U, 52U, and 54U racks.
- **Start empty:** Build each rack from scratch, duplicate existing racks, or add new ones as your design grows.
- **Drag-and-drop equipment:** Position devices at specific rack units and adjust layouts easily.
- **Equipment catalogue:** Includes representative Nutanix NX G10 appliances, switches, firewalls, patch panels, UPS devices, KVMs, and other rack peripherals.
- **Custom equipment:** Add, edit, and remove custom equipment definitions with dimensions, power, and weight.
- **Colour coding:** Assign colours to racks, group equipment by function, and override individual device colours.
- **Live rack calculations:** View occupied and available rack units, estimated typical/maximum power, and equipment/cabinet weight.
- **Project portability:** Save and import project JSON, export equipment/BOM data to CSV, and print rack layouts.
- **Standalone operation:** Open the HTML application in a modern browser; no backend deployment is required.

## Quick Start

1. Download the latest `Nutanix_Rack_Designer.html` file from this repository (or the latest release).
2. Open it in Chrome, Edge, or Firefox.
3. Create or edit your data centres, then add a rack.
4. Select equipment from the catalogue and drag it into the rack.
5. Review the power, weight, and space totals. Save your project as JSON for backup or sharing.

> **Tip:** Export your project JSON regularly. Browser-local data can be lost when browser storage is cleared or you switch devices or browsers.

## Who Is It For?

Rack-Forge is designed for data centre planning, HCI deployments, network/security rack layouts, lab builds, and infrastructure proposals. Nutanix equipment is a particular focus, but the designer also supports third-party networking and peripheral hardware.

## Free Use and Distribution

Rack-Forge is intended to be **free to use, copy, and distribute**. You can use it for personal projects, education, internal enterprise planning, and customer design work.

For unambiguous legal permission to modify and redistribute the source, this project should ship with a `LICENSE` file. The **MIT License** is a recommended permissive option: it allows use, modification, and redistribution—including commercial use—while preserving its copyright and license notice. The repository's actual `LICENSE` file controls the legal terms.

Free software does not mean that professional services, custom development, or optional proprietary add-ons must also be free.

## Optional Paid Services and Features

Rack-Forge's free version can be used without purchasing support.

For organizations that want more, **paid services and enhanced features are available on request**, such as:

- Deployment assistance, onboarding, training, and priority support
- Custom equipment catalogues and vendor-specific templates
- Advanced power, cooling, capacity, and resilience reporting
- Multi-user collaboration, approval workflows, and enterprise integrations
- Custom branding, feature development, and tailored deployments

For enquiries, open a GitHub Issue or use the contact details provided by the repository maintainer. Availability, scope, and pricing are agreed separately.

## Accuracy and Engineering Disclaimer

Rack-Forge is a **planning and visualization tool**, not a substitute for certified equipment specifications or a site-approved low-level design.

Catalogue dimensions, weight, and power figures may be estimates or depend on the exact hardware SKU and configuration. Before installation, confirm all values against manufacturer documentation and the data centre's power, cooling, floor-loading, and operational requirements.

Product names and trademarks belong to their respective owners. Rack-Forge is an independent planning tool and is not affiliated with or endorsed by Nutanix or other referenced manufacturers unless explicitly stated.

## Contributions and Feedback

Issues, bug reports, feature requests, and contributions are welcome. Please use GitHub Issues to report problems or suggest improvements. Check the repository's contribution guidelines, if provided, before submitting pull requests.

---

**Rack-Forge — Design freely. Plan confidently. Scale when ready.**
