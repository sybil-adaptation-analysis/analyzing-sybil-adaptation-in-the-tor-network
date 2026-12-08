# Creating control groups
To generate the control groups, we first need to generate the adequate database.
This database ensures to select only `Valid` and `Running` relays.
Then the joiner joins the db into a single table.
```
python generate-db-with-valid-and-running-rejected-fingerprints/main.py \
    --descriptors /path/to/extracted/server-descriptors \
    --consensuses /path/to/extracted/consensuses \
    --rejected ../datasets/all-rejected-fingerprints-2018-2026.json \
    --output tor_2018_2026.sqlite

python generate-db-with-valid-and-running-rejected-fingerprints/joiner.py
```

This final joined database structure is then fed to the control group creation script.

```
cd create-control-groups
python main.py
```
