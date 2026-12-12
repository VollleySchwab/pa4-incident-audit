# Pipeline Incident Audit

## Fault 1: Incorrect latency data type

Symptom: Tests failed with a ValueError when parsing decimal latency values such as 12.5.

Cause: The parse_line function used int() to convert latency values, but the log contains decimal numbers.

Fix: Changed int(parts[3]) to float(parts[3]) in linkwatch.py.

Prevent: Add automated tests that include decimal latency values.

## Fault 2: Division by zero in uptime calculation

Symptom: The test_uptime_no_devices test failed with a ZeroDivisionError.

Cause: The uptime_percent function attempted to divide by zero when there were no devices.

Fix: Changed the condition from total < 0 to total <= 0 in linkwatch.py.

Prevent: Add automated tests for zero-device and negative-device scenarios.

## Fault 3: Down devices are not sorted

Symptom: Tests failed because the down device list was returned in the wrong order.

Cause: The summarize function collected down device names without sorting them alphabetically.

Fix: Wrapped the down device list comprehension in sorted() in linkwatch.py.

Prevent: Add tests that verify the ordering of returned device lists.

## Fault 4: GitHub Actions uses the wrong branch name

Symptom: The GitHub Actions workflow would not run when changes were pushed to the main branch.

Cause: The workflow was configured to trigger on pushes to the master branch, but the repository uses main.

Fix: Changed branches: [master] to branches: [main] in .github/workflows/ci.yml.

Prevent: Ensure CI workflow branch triggers match the actual repository branch names.

## Fault 5: Jenkins installs pytest outside the virtual environment

Symptom: The Jenkins Test stage could fail because pytest was not installed in the virtual environment.

Cause: The Install stage used pip directly instead of the virtual environment's Python interpreter.

Fix: Changed the installation command to use .venv/bin/python -m pip install -q pytest.

Prevent: Always install dependencies using the same virtual environment interpreter that runs the tests.

## Fault 6: Dockerfile missing server.py

Symptom: The Docker container would fail to start because server.py was missing.

Cause: The Dockerfile copied linkwatch.py and data/ but did not copy server.py.

Fix: Added COPY server.py ./ to the Dockerfile.

Prevent: Verify that every file referenced by the container startup command is copied into the image.

## Fault 7: Incorrect Docker Compose ports format

Symptom: Docker Compose failed validation because services.linkwatch.ports was not an array.

Cause: The ports mapping was written as a single string instead of a YAML list.

Fix: Changed ports: "8804:8804" to a list containing "- 8804:8804".

Prevent: Validate compose.yaml using docker compose config before deploying.

## Fault 8: Invalid Ansible cache_valid_time value

Symptom: The Ansible playbook could fail because cache_valid_time was configured with an invalid value.

Cause: The cache_valid_time setting used the text "one hour" instead of an integer number of seconds.

Fix: Changed cache_valid_time: one hour to cache_valid_time: 3600 in ansible/site.yml.

Prevent: Check Ansible module documentation to confirm configuration values use the correct data types and units.
