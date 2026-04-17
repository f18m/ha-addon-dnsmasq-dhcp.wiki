# New Developments

When adding new features or doing bugfixes, it's best to push them first in the [beta branch](https://github.com/f18m/ha-addon-dnsmasq-dhcp/tree/beta).
First of all, checkout the **main** branch and then:

```sh
make recreate-beta-branch
```

This will **overwrite** the beta branch with all contents of the main branch.
The beta branch should have its config.yaml file automatically adjusted with:

```
version: beta
slug: dnsmasq-dhcp-beta
name: Dnsmasq-DHCP BETA
stage: experimental
```

To test these new developments:
1. Make sure that the CI/CD pipeline for the BETA branch has completed and that there is a BETA docker image in the [docker registry](https://github.com/f18m/ha-addon-dnsmasq-dhcp/pkgs/container/amd64-addon-dnsmasq-dhcp) with "BETA" tag
2. Make sure you have git-cloned the [ha-addons-repo](https://github.com/f18m/ha-addons-repo)
3. Cd into the `ha-addons-repo`  and run its `bump.sh` script, which will create 1 commit. Push it.
4. In HomeAssistant UI, go to the "Settings->Addons" page and hit the refresh icon. The new release should be visible in the "beta" channel of the "Dnsmasq-DHCP BETA" addon.
5. Install it and test all features; see also [using the beta version docs](https://github.com/f18m/ha-addon-dnsmasq-dhcp/blob/main/DOCS.md#using-the-beta-version) on how to force-refresh the docker image for the BETA version and sync the DHCP leases DB between stable/beta

Once the new developments are ready, open a PR to merge the `beta` branch in the `main` branch.
Once merged, fix the `main` branch config.yaml to look like:

```
version: 4.0.1
slug: dnsmasq-dhcp
name: Dnsmasq-DHCP
stage: stable
```

These changes can be done by running 

```sh
make adjust-config-for-main-branch
```

Finally follow up with the next section


# New Release

When the `main` branch is ready to be released, follow these steps in order:

1. Bump the version in config.yaml
2. In Github go to "Releases" and create a new one. The git tag should match **exactly** the new version bumped in config.yaml. The [github pipeline](https://github.com/f18m/ha-addon-dnsmasq-dhcp-server/blob/main/.github/workflows/publish.yaml) will fail if they don't match.
3. Make sure you have git-cloned the [ha-addons-repo](https://github.com/f18m/ha-addons-repo)
4. Cd into the `ha-addons-repo`  and run its `bump.sh` script, which will create 1 commit. Push it.
5. In HomeAssistant UI, go to the "Settings->Addons" page and hit the refresh icon. The new release should be visible in the "stable" channel of the "Dnsmasq-DHCP" addon.