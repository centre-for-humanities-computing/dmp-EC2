# EuropeanCity² (EC2) Data Management Plan

This repository contains the living Data Management Plan (DMP), dataset specifications, and submitted DMP for **EuropeanCity² (EC2)**. This Horizon Europe project explores computational methods for democratic innovation, including agent-based and quantum voting simulations. The DMP describes how the project applies the FAIR data principles.

## 📄 Key Files

- [Living DMP (template v1.1)](horizon_template_v1_1_ec2.md) describes the project's current data management practices.
- [Dataset inventory](data-specification/data-collections.csv) lists the datasets, file formats, access classifications, storage locations, and contacts.
- [Data specification guide](data-specification/README.md) explains the metadata tables and their roles. Each dataset has [format and provenance files](data-specification/data_set-format_provenance/).
- [Submitted DMP (D1.2, PDF)](output/EC2%20D1.2%20Data%20Management%20Plan%2010.52.27%E2%80%AFAM.pdf) preserves the version submitted on 30 June 2025.

## 📁 Repository Structure

```text
.
├── .gitignore
├── README.md                          # Repository overview
├── horizon_template_v1_1_ec2.md       # Living DMP, template v1.1
├── data-specification/
│   ├── .gitignore
│   ├── README.md                      # Guide to the metadata tables
│   ├── data-access-control.csv        # Dataset access permissions
│   ├── data-archiving.csv             # Archiving plans
│   ├── data-collections.csv           # Dataset inventory
│   ├── data-event-log.csv             # Data management events
│   ├── data-provenance.csv            # Sources, collection methods, and legal basis
│   ├── data-systems.csv               # Storage and computing infrastructure
│   ├── data_set-format_provenance/
│   │   ├── <dataset>_format.md        # File formats for each dataset
│   │   └── <dataset>_provenance.md    # Provenance for each dataset
│   └── org-data-access-control.csv    # Data sharing between organizations
└── output/                            # Submitted deliverables
    └── EC2 D1.2 Data Management Plan 10.52.27 AM.pdf
```

## 🔁 Versioning

Git tracks changes to the living DMP and dataset specifications. The version table in the Markdown template records publication dates and revisions. The PDF in `output/` remains unchanged as a historical record.

## 📜 License

All non-sensitive metadata and documentation are provided under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

## 🔗 Related Resources

- Project website: https://eurocity2.eu/
- Zenodo archive (when published): _TBD_
- GitHub issues and pull requests are used for change tracking and review.

---

Maintained by [Centre for Humanities Computing, Aarhus University](https://chc.au.dk).
