## obczaić projekty:
- difftastic - https://github.com/Wilfred/difftastic  - można by wykrywać refactor który nic nie zmienia
- https://www.plasticscm.com/features/xmerge - umie robić : > Moved code detection
> Xdiff identifies fragments of code that have been moved and link them to ease navigation. Xdiff uses a similarity algorithm that identifies fragments of code that have been modified within a user-specified threshold. Even if the code was moved and then changed, Xdiff still detects it as the same block of code.

> Xdiff lets you navigate between the fragments and run an independent diff on the moved fragment.
 - https://difftastic.wilfred.me.uk/tricky_cases.html
 - https://github.com/ymattw/ydiff

## Problemy:
- Bardzo dużo wykrytych bloków dla min block lines = 2 https://github.com/StarfishStorage/ansible/pull/1552/changes
- Podmiana fragmentu kodu na inny! https://github.com/StarfishStorage/starfish/pull/20044/changes/7af6b4831c87e29ec437c0f876c470b7b3ebde15
  linie 675
- Złe bloki na starym kodzie: https://github.com/StarfishStorage/starfish/pull/18258/commits/b1ef43d27ea6611c6e40373a296b637a827cb369
- Dobry przykład na wybór lepszego bloku do pokazania: https://github.com/StarfishStorage/starfish/pull/17808/files
- Tu jest masakra: https://github.com/StarfishStorage/starfish/pull/7774 -> linia: `COALESCE((COALESCE(sf.calculated_aggrs.rec_aggrs, subdir.rec_aggrs)->>'dirs')::BIGINT, 0) AS r`
- dużo za dużo bloków pokazuje tutaj: https://github.com/StarfishStorage/starfish/pull/13515/files I tutaj: https://github.com/StarfishStorage/starfish/pull/14420/files
- mógłby wybierać lepsze bloki: https://github.com/StarfishStorage/starfish/pull/13156/commits/70fed52220f0b2473452c7c6d92aef47d120fcfa
- kiepsko wykrywa usunięcie context managera (plik agent/src/sfcopy/win_copy.py): https://github.com/StarfishStorage/starfish/pull/11828/files
- HTML injection: https://github.com/StarfishStorage/starfish/pull/11514
- plusik się chowa (on Firefox at least: https://starfishstorage.slack.com/archives/CQUPY3TMF/p1643027955236800?thread_ts=1643027922.236400&cid=CQUPY3TMF)
- Good example for detecting new line: https://github.com/firebase/quickstart-js/pull/385/files
   Part with: `<script src="/__/firebase/6.5.0/firebase-app.js"></script>`

- IDEA: remove all whitespaces from lines in single block and then start comparing - in theory it would detect splitting line into multiple lines
Nice example where it could work: https://github.com/StarfishStorage/starfish/pull/6917/files
- Why code:
```
        self.verify_query(['--iname', 'TEST'], ['TEST', 'test', 'TeSt', 'tEsT'])	
        self.verify_query(['--iname', 'T[e]st'], ['TEST', 'test', 'TeSt', 'tEsT'])  # character regex	
        self.verify_query(['--iname', '*Test'], ['TEST', 'test', 'TeSt', 'tEsT'])  # Not treated as regular expression
```
 wasn't detected as moved block in https://github.com/StarfishStorage/starfish/pull/6746/files
- Reviewing XML or HTML does not work - https://github.com/StarfishStorage/sf-packaging/pull/517/files [FIXED]
- https://github.com/StarfishStorage/starfish/pull/6050/files - stress test - 32K zmienionych linii
- https://github.com/StarfishStorage/starfish/pull/5588/files
  why line `job_singleton = f"""ARRAY[json_build_object(` is not in detected block?
  Explained: indentation changed - see point `do not break block because of indentation change`
- https://github.com/StarfishStorage/starfish/pull/5577/commits/fb4e96735fbbef974f34cab6705254754d279577
  look for """ changed to """, in  wait_for_column() method  => why this line is not in moved block?
- changes which were shown next to each other should have maching priority:
![](http://students.mimuw.edu.pl/~ma248357/neighbours_priority.png)
(Examples: image from https://github.com/StarfishStorage/starfish/pull/5423/files    
Second example: https://github.com/StarfishStorage/starfish/pull/6475/files )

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
- do not break block because of indentation change - calculate most common indentation for block and then show diff
- Block side by side comparison?
- How to highlight changes for overlapping blocks?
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
- Work in Github Unified mode (not split mode)

Interesting PullRequests:
- https://github.com/StarfishStorage/starfish/pull/5423/files
- https://github.com/StarfishStorage/starfish/pull/5305/files
- https://github.com/StarfishStorage/starfish/pull/5313/files
- https://github.com/StarfishStorage/starfish/pull/5351/files
- https://github.com/StarfishStorage/starfish/pull/5360/files
- https://github.com/StarfishStorage/starfish/pull/5541/commits/c7ea98a0247b71f6373478182d7d35b7d5b964e8
- https://github.com/StarfishStorage/starfish/pull/5739/files - JS version is really slow
- https://github.com/StarfishStorage/starfish/pull/6746/files - many duplicated and overlapping blocks
- https://github.com/StarfishStorage/starfish/pull/9460/files - refactor of parallel removes in pgloader

Used external libraries:
  - diff_match_patch: https://github.com/google/diff-match-patch
