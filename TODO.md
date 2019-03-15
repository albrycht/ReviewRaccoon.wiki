- remove white line from end of matching block
- marge nearby block before filtering example:

REMOVED:
  ```
    def simulate_stop_service(self, service):
        with MeasureTime(f"deactivating {service}"), silence_http_debug():
            logger.info(f"deactivating {service}")
            self._activated_services.discard(service)
            self.get_api(service).deactivate(retrier=NOOP_RETRIER)

    def simulate_start_service(self, service):
        with MeasureTime(f"activating {service}"), silence_http_debug():
            logger.info(f"activating {service}")
            self._activated_services.add(service)
            self.get_api(service).activate(retrier=NOOP_RETRIER)
  ```
ADDED:
  ```
    def simulate_stop_service(self, service_name):
        with MeasureTime(f"deactivating {service_name}"), silence_http_debug():
            self._activated_services.discard(service_name)
            self.sf.deactivate_service(service_name)

    def simulate_start_service(self, service_name):
        with MeasureTime(f"activating {service_name}"), silence_http_debug():
            self._activated_services.add(service_name)
            self.sf.activate_service(service_name)
  ```
- do not break block because of indetation change - calculate most common indentation for block and then show diff
- Eliminate duplicated blocks - if one is completely inside another it should be ignored:
  Example:
  ```
  REMOVED FILE:
  1: 11111111111111111111111111
  2: 22222222222222222222222222
  3: 33333333333333333333333333
  4: 11111111111111111111111111
  5: 22222222222222222222222222
  6: 33333333333333333333333333
  ADDED FILE
  1: 11111111111111111111111111
  2: 22222222222222222222222222
  3: 33333333333333333333333333
  4: 11111111111111111111111111
  5: 22222222222222222222222222
  6: 33333333333333333333333333
  ```
  It should detect that removed lines 1-3 are duplicated by added lines 4-6 and ignore them becase it is completely
  inside larger detected block.

- How to show multiple overlapping blocks (different changed for each block) - example PR: 
  https://github.com/StarfishStorage/starfish/pull/5305/files
  https://github.com/StarfishStorage/starfish/pull/5313/files
  https://github.com/StarfishStorage/starfish/pull/5351/files
  https://github.com/StarfishStorage/starfish/pull/5360/files
- Block side by side comparison?
- Adding or removing empty line (or only whitespaces) do not breaks matching blocks
- How to link multiple overlapping blocks
- highlight indetation change
  - use better diff options like diff_cleanupSemantic
- highlight should not break code key words highlight
- join nearby blocks if they are separated by 1 or 2 lines. Example:
Removed:
```
        CREATE TEMP TABLE IF NOT EXISTS dir_history_with_all_tags_table_name ON COMMIT DROP AS (	
            SELECT DISTINCT dir.id,	
            dir.path,	
            dir.depth,	
            array_agg(CASE WHEN tag_namespace.name = '' THEN '' ELSE tag_namespace.name || ':' END || tag_name.name)	
                AS explicit_tags	
        FROM sf.dir_history AS dir	
            JOIN sf.tag_value AS tag ON fs_entry_id = dir.id	
            JOIN sf.tag_name AS tag_name ON tag.name_id = tag_name.id	
            JOIN sf.tag_namespace AS tag_namespace ON tag_name.namespace_id = tag_namespace.id	
        WHERE dir.volume_id = :volume_id	
            AND tag.name_id IN ({tag_subquery})	
            AND tag.volume_id = dir.volume_id	
        GROUP BY dir.history_id	
        );	
    """
```
Added:
```
                CREATE TEMP TABLE IF NOT EXISTS dir_history_with_all_tags ON COMMIT DROP AS (
                    SELECT DISTINCT dir.id,
                    dir.path,
                    dir.depth,
                    array_agg(CASE WHEN tag_namespace.name = '' THEN '' ELSE tag_namespace.name || ':' END || tag_name.name)
                        AS explicit_tags
                FROM sf.dir_history AS dir
                    JOIN sf.tag_value AS tag ON fs_entry_id = dir.id
                    JOIN sf.tag_name AS tag_name ON tag.name_id = tag_name.id
                    JOIN sf.tag_namespace AS tag_namespace ON tag_name.namespace_id = tag_namespace.id
                WHERE dir.volume_id = :volume_id
                    AND tag.name_id IN (SELECT * FROM {_TAG_NAMESPACES_AND_NAMES_TO_IDS_TABLE_NAME})
                    AND tag.volume_id = dir.volume_id
                GROUP BY dir.history_id
                );
            """
```

- After clicking on some block (so url contains #detected-block...) expanding additional code jumps back to clicked block
It should detect 1 block instead of 2 blocks
- Work in Github Unified mode (not split mode)




Used external libraries:
  - Fuzzyset: https://github.com/Glench/fuzzyset.js
  - diff_match_patch: https://github.com/google/diff-match-patch
