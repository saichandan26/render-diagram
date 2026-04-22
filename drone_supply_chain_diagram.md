# Drone Supply Chain Diagrams

These diagrams are based on the supply-chain structure described in `Drone Draft 04Mar2026.docx`, but split into three separate views.

## 1. Market Structure: Two Markets and Their Main Players

```mermaid
flowchart TD
    A["Agricultural Drone Markets in Nalgonda"] --> U["Unregulated Drone Market"]
    A --> R["Regulated Drone Market"]

    subgraph UChain["Unregulated Drone Market"]
        U1["Component manufacturers in China and East Asia"] --> U2["Importers / grey-market component supply"]
        U2 --> U3["Regional sellers in Nalgonda"]
        U3 --> U4["Unregulated drone service providers"]
        U4 --> U5["Farmers"]
    end

    subgraph RChain["Regulated Drone Market"]
        R1["DGCA-certified private companies"] --> R2["Type-certified drones with UIN"]
        R2 --> R3["Regulated sellers / distribution channels"]
        R3 --> R4["Regulated service providers"]
        R4 --> R5["Farmers"]

        R3 --> S1["Subsidised path:\nIFFCO / Coromandel / SHGs"]
        R3 --> S2["Unsubsidised path:\ndirect buyers"]
    end
```

## 2. Regulated Drone Market

```mermaid
flowchart TD
    R0["Regulated Drone Market"] --> R1["DGCA-certified private companies\n(Marut, Daksha, Aries, etc.)"]
    R1 --> R2["Type-certified drones with UIN"]
    R3["Weak or missing local node in Nalgonda"] --> R1

    R2 --> S0["Subsidised regulated path"]
    R2 --> N0["Unsubsidised regulated path"]

    subgraph Subsidised["Subsidised Regulated Path"]
        S0 --> S1["Lead Fertiliser Companies\n(IFFCO / Coromandel)"]
        S1 --> S2["Women SHGs and other beneficiaries\n(Namo Drone Didi / IFFCO initiative)"]
        S2 --> S3["Two-week training\n+ pilot licence"]
        S2 --> S4["Drone service provision to farmers"]
        S5["Company-controlled after-sales,\nrepairs, and spare parts\n(often delayed)"] --> S2
        S6["Transport support uneven;\nfield mobility remains a constraint"] --> S2
        S4 --> S7["Farmers"]
    end

    subgraph Unsubsidised["Unsubsidised Regulated Path"]
        N0 --> N1["Direct sale to interested buyers"]
        N1 --> N2["DGCA-authorised training centre"]
        N2 --> N3["Licensed service providers"]
        N4["Formal loans easier to access"] --> N3
        N5["After-sales support mostly outside district\nthrough company / Hyderabad channels"] --> N3
        N3 --> N6["Custom hiring / spraying services"]
        N6 --> N7["Farmers"]
    end
```

## 3. Unregulated Drone Market

```mermaid
flowchart TD
    U0["Unregulated Drone Market"] --> U1["Component manufacturers in China and East Asia"]
    U1 --> U2["Importers / grey-market component supply"]
    U2 --> U3["Regional sellers in Nalgonda\n(local assembly + sales)"]
    U4["Local agrarian capital\nand caste-class networks"] --> U3

    U3 --> U5["Informal operating training\n(2-6 days)"]
    U3 --> U6["Local spare parts,\nrepair, and maintenance network"]
    U3 --> U7["Unregulated drone service providers\n(own-account rural operators)"]
    U8["No UIN, no valid DGCA pilot licence,\nno formal credit"] --> U7
    U6 --> U7

    U7 --> U9["Operational bundle:\nbatteries, stabiliser, controller,\nsmartphone app, helper, used SUV"]
    U7 --> U10["Custom hiring / spraying services"]
    U10 --> U11["Farmers in paddy and cotton"]
    U11 --> U12["Small farmers often coordinate\nto aggregate acreage"]
```

Key contrast captured across the three diagrams:

- The first diagram is only the market structure and main players.
- The second diagram explains the regulated market and its subsidised and unsubsidised paths.
- The third diagram explains the unregulated market, including local assembly, repair, and service provision.
