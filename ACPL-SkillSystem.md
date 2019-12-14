Basic informations:

ACPL_SkillSystem is "plug-in and play" addon which may be configured by user or missionmaker. This system sets skills of every unit on map to settings defined in addon settings or module placed in mission. The configuration defined by module is alway loaded as the last one so CBA settings are aplied only if mission don't have any configurations.

Usage:

* Basic configuration can be found in addon settings.

* Settings Module:
- This module sets custom AI skills settings for mission.
- To configure custom AI skill settings in mission Settings Module must be placed.
- To exclude units from changing their skills do synchronize them with the module.
- When settings are loaded for first time skills of all not excluded units will be restarted.

* Reload Module:
- This module resets skills settings of every unit on the map.

* Exclude Module:
- This module exclude synchronized units from SkillSystem.
- To exclude unit from SkillSystem synchronize it with the module.

* Unit Custom Settings Module:
- This module sets custom settings for synchronized units. Synchronized units will be also excluded from the SkillSystem.
- To add custom settings place module on the map and synchronize units to whom settings should be aplied.