# Artifactory Repository Cleaner

## Overview
This project automates the clean-up of outdated or unused artifacts in **JFrog Artifactory** repositories.  
It supports two main operations:
- **Move** outdated artifacts to a designated deletion folder (`__to_be_deleted__`)
- **Delete** artifacts that have been marked for deletion after a configured retention period

Each repository's clean-up criteria is defined in a JSON configuration file, allowing for **per-repository rules**.

---

## Features
- Supports **Generic** and **Docker** package types
- Configurable clean-up criteria:
  - Maximum artifact age
  - Last download age
  - Custom "keep" and "delete" properties
- **Dry run** mode to simulate changes before execution
- Detailed logging of moved and deleted files
- Automatic removal of empty directories

---

## Repository Structure
```
.
├── config_reader.py       # Loads and parses the JSON config
├── example.json           # Example repository cleanup config
├── main.py                # Entry point for the script
├── mover.py               # Core logic for moving/deleting artifacts
└── README.md              # Project documentation
```

---

## Example Configuration
```json
{
    "repos": [
        {
            "name": "repository-name-1",
            "url": "https://jfrog.domain.com/artifactory/repository-name-1/",
            "package_type": "Generic",
            "criteria": {
                "max_age_months": 12,
                "last_download_max_age_months": 24
            },
            "to_be_deleted_max_age_months": 6
        }
    ]
}
```

---

## How It Works
The program follows these steps:

1. **Read Command-Line Arguments**  
   - Artifactory credentials  
   - Config file path  
   - Mode (`move` or `delete`)  
   - Active run flag (`--active`)  

2. **Load JSON Config**  
   - Parse repository definitions  
   - Extract clean-up criteria  

3. **Process Each Repository**  
   - Identify outdated artifacts using Artifactory Query Language (AQL)  
   - Move them to `__to_be_deleted__` (or simulate in dry-run)  
   - Handle artifacts marked with "keep" or "delete" properties  

4. **Delete Expired Artifacts**  
   - Remove items older than `to_be_deleted_max_age_months` from `__to_be_deleted__`  

5. **Report Summary**  
   - Total artifacts processed  
   - Size of moved/deleted files  

---

## UML Program Flow

```mermaid
flowchart TD
    A[Start] --> B[Collect CLI Arguments]
    B --> C[Load JSON Config via ConfigRead]
    C --> D[Loop Through Repositories]
    D --> E{Mode?}
    E -->|Move| F[Find Outdated Artifacts]
    F --> G[Check 'keep' and 'delete' Properties]
    G --> H[Move Artifacts to __to_be_deleted__]
    E -->|Delete| I[Find Artifacts in __to_be_deleted__ Older Than Threshold]
    I --> J[Delete Artifacts]
    H --> K[List File Sizes]
    J --> K
    K --> L[Print Summary]
    L --> M[End]
```

---

## Usage
```bash
python main.py   --config-file example.json   --artifactory-username myuser   --artifactory-token mytoken   --mode move   --active
```

- **Dry Run**: Omit `--active` to simulate actions
- **Delete Mode**: Set `--mode delete` to remove old artifacts in `__to_be_deleted__`

---
