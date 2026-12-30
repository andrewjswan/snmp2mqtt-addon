# Changelog

## 2026.12.1 - 2026-12-30

- Add Home Assistant MQTT `switch` entities (`SNMP SET`) support
- Add `write_community` option for targets

## 2026.6.1 - 2026-06-30

- Add `state_class` option for sensors

## 2026.4.3 - 2026-04-15

- Fix `bigint` warning

## 2026.4.1 - 2026-04-14

- Migrate to HA App system

## 2025.11.1 - 2025-11-16

- Remove deprecated `codenotary` fields
- Remove `armv7` support

## 2025.10.3 - 2025-10-10

- Bump snmp2mqtt to 1.0.18

## 2025.10.1 - 2025-10-10

- Bump snmp2mqtt to 1.0.17
- Change Home Assistant Discovery

## 2025.5.1 - 2025-04-26

- Bump snmp2mqtt to 1.0.16

## 2025.2.1 - 2025-02-05

- Remove `via_device`

## 2024.11.3 - 2024-11-08

- Publication in the general repository

## 2024.4.13 - 2024-04-18

- Add `online` mode to sensor `availability_mode`

## 2024.4.9 - 2024-04-17

- Run script update
- Technical improvements

## 2024.4.7 - 2024-04-16

- Add `availability_mode` to `sensors` scheme, valid entries are `all`, `any`, and `latest`. (default: `all`)

## 2024.4.5 - 2024-04-15

- Add `template` to target sensor scheme

## 2024.4.3 - 2024-04-15

- Hide MQTT username/password in logs

## 2024.4.1 - 2024-04-13

- Add `entity_category` to Sensor for Home Assistant
- Add `mac` to Device for Home Assistant connections
- Add `base_topic`, `host_name_as_target` to MQTT settings
- Bump dependencies
- Switch to https://github.com/andrewjswan/snmp2mqtt repository

## 2024.4.0 - 2024-04-11

- Initial release.
