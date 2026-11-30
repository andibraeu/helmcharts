## ⚠️ Action required: Stalwart v1.2

Chart 2.1 ships Stalwart v1.2. When upgrading from chart 2.0.x (Stalwart v1.1):

1. **Add the new role permissions.** Mail rules, junk e-mail lists, calendar
   settings and Exchange need permissions that default roles created by an
   earlier version lack. Upgrade with
   `extraEnv.STALWART_UPDATE_ROLE_PERMISSIONS: "true"` and remove the variable
   after the first successful start.
2. **Re-enter SMTP relay credentials.** Relay routes that used `authUsername`
   and `authSecret` lose their credentials; enter them again in the new `auth`
   setting, otherwise outbound mail through the relay fails.
3. **Update the spam filter rules** by running a `SpamFilterMaintenance` task
   with `maintenanceType: updateRules`.

See the [Stalwart release notes](https://github.com/stalwartlabs/stalwart/releases)
for v1.2.0 to v1.2.2.

## ⚠️ Breaking change: Stalwart v1

Chart 2.x ships Stalwart v1. Stalwart v1 uses a new database layout and
**cannot open a v0.16 data store** – upgrading in place from chart 1.x leaves
the server unable to start.

### Upgrading from chart 1.x

1. Make sure you are running chart `1.0.7` (Stalwart v0.16.27), the version
   required by the migration tool.
2. Create a new, empty data store and migrate your data with
   [stalwart-migrate](https://github.com/stalwartlabs/stalwart-migrate)
   (see the [official migration guide](https://stalw.art/docs/migration/upgrade-0-16/)).
3. Point `config` to the new data store and upgrade to chart 2.x.
4. Start once with `extraEnv.STALWART_UPDATE_ROLE_PERMISSIONS: "true"` so the
   default roles get the permissions added in v1, then remove the variable.

To stay on v0.16, pin the chart to `1.0.7` or set `image.tag: v0.16.27`.

See the chart README ("Upgrading from 1.x to 2.0") for details.
