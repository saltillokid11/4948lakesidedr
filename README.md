# 4948 Lakeside Dr — Property Records & Planning Repository

Official property records, county filings, surveys, septic documentation, GIS/LIDAR maps, and site planning studies for **4948 Lakeside Dr, Langley, WA 98260** (Unincorporated Island County, Whidbey Island).

## Property Summary

| Attribute | Details |
| :--- | :--- |
| **Address** | 4948 Lakeside Dr, Langley, WA 98260 |
| **Jurisdiction** | Unincorporated Island County, WA |
| **Assessor Parcel Number (APN)** | `S7030-03-00036-2` |
| **Property ID (PID)** | `262183` |
| **Subdivision** | Goss Lake Park, Division No. 3 (Remainder of Lot 36) |
| **Zoning** | Rural Residential (RR) |
| **Acreage** | 1.63 Acres (Assessor) / 1.619 Acres (GIS) |
| **Coordinates** | `48.03306° N, 122.47961° W` |

## Key Documents

- **[Property Master Dossier (`house.md`)](house.md)** — Complete property reference including core identifiers, recorded easements and encumbrances, buried utilities locator (septic, water, power, propane, telecom), permit ledger, boundary survey summaries, CC&Rs, zoning rules, and county contacts.
- **[Frontage Garage & Driveway Feasibility Study (`garage_and_driveway_feasibility.md`)](garage_and_driveway_feasibility.md)** — Engineering, geotechnical, easement, setback, septic clearance, and driveway access analysis for building a detached garage/shop and driveway near Lakeside Drive.

## Repository Structure

```text
.
├── README.md
├── house.md                              # Master property dossier and document index
├── garage_and_driveway_feasibility.md    # Frontage garage & driveway feasibility study
├── documents/
│   ├── Recorded_Documents/               # Deeds (Warranty, Quit Claim, Deed of Trust) & utility easements (PSE, WhidbeyTel)
│   ├── Surveys_and_CCRs/                 # 1995 & 2018 boundary surveys and Goss Lake Park CC&Rs / amendments
│   ├── Water_Septic/                     # Septic as-built (PT-094-01), inspection & pumping reports, soil logs, DOH guides
│   ├── 25_0262_*.pdf                     # 2025 Island County mechanical permit (heat pump) files
│   ├── Goss_Lake_Park_Div_*_Plat_Map_*.pdf # Recorded subdivision plat maps (Divisions 1–3)
│   ├── Island_County_Zoning_Atlas_Section_465.pdf
│   ├── Island_County_OSS_Homeowner_Guide.pdf
│   ├── assessor_property_record.json     # Island County Assessor GIS attribute export
│   └── parcel_S7030_03_00036_2.geojson   # Parcel boundary GeoJSON
└── maps/
    ├── annotated_property_aerial_map.png # Annotated aerial overview of the parcel
    ├── annotated_lidar_elevation_map.png # Annotated 2024 LIDAR elevation / hillshade map
    ├── topographic_contours_closeup.png  # Close-up topographic contour map
    ├── survey_1995_page-1.png            # High-res preview of 1995 boundary survey (AFN 95004806)
    ├── survey_2018_page-1.png            # High-res preview of 2018 boundary survey (AFN 4451364)
    ├── easements_preview/                # Rendered previews of recorded utility easements
    └── ...                               # Plat crops, septic as-built views, soil log scans, and imagery
```

## Quick Links to Key Reference Maps

- [Annotated Property Aerial Map](maps/annotated_property_aerial_map.png)
- [Annotated LIDAR Elevation Map](maps/annotated_lidar_elevation_map.png)
- [Topographic Contours Close-up](maps/topographic_contours_closeup.png)
- [1995 Boundary Survey (AFN 95004806)](maps/survey_1995_page-1.png)
- [2018 Boundary Survey (AFN 4451364)](maps/survey_2018_page-1.png)
- [Septic As-Built Plot Plan (PT-094-01)](documents/Water_Septic/Septic_Asbuilt_PT-094-01_Page2.png)
