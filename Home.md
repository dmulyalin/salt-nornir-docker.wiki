# Collection of examples

Here follows a number of gif samples to demonstrate some of Nornir Proxy Minion capabilities.

## Using CLI to retrieve show commands output

This examples shows output for "show clock" command from Cisco IOS-XE, IOS-XR and NX-OS
devices using Netmiko, NAPALM, Scrapli and PyATS plugins.

<details><summary>GIF - nr.cli demo</summary>
<img src="nr_cli_example.gif">
</details>

<details><summary>Commands used in demonstration</summary>

```
salt nrp1 nr.nornir hosts
salt nrp1 nr.nornir connections
salt nrp1 nr.cli "show clock" plugin=netmiko
salt nrp1 nr.cli "show clock" plugin=scrapli
salt nrp1 nr.cli "show clock" plugin=napalm
salt nrp1 nr.cli "show clock" plugin=pyats
```
</details>


## Parsing CLI output - screen scraping

Salt-Nornir provides integration with TextFSM based NTC-Templates, NAPALM getters, PYATS Genie parsers,
TTP custom and repository templates.

In addition to parsing, SaltStack has [output modules](https://docs.saltproject.io/en/latest/ref/output/all/index.html) providing
capability to output structured data results in a variety of formats.

This example shows how to parse show commands output for Cisco IOS-XE, IOS-XR and NX-OS devices.

<details><summary>GIF - nr.cli parsing demo</summary>
<img src="nr_cli_parsing_examples.gif">
</details>

<details><summary>Commands used in demonstration</summary>

```
salt nrp1 nr.cli "show ip route" ntfsm=True --out=pprint
salt nrp1 nr.task nornir_napalm.plugins.tasks.napalm_get getters='["facts"]' --out=yaml
salt nrp1 nr.cli "show version" plugin=pyats parse=True --out=json
salt nrp1 nr.cli "show clock"  run_ttp="{{ time }} {{ zone }} {{ weekday }} {{ month }} {{ day }} {{ year }}" --out=table
salt nrp1 nr.cli run_ttp="ttp://misc/Netmiko/cisco.iosxr.cfg.interface.txt" FC=xr
```
</details>

Alternatively, can invoke SaltStack Python API on Salt-Master to consume structured
data produced by screen scraping.

<details><summary>nr.cli parsing using Python API</summary>

```
import salt.client

client = salt.client.LocalClient()

# same as - salt nrp1 nr.cli "show ip route" ntfsm=True
parse_ntc_textfsm_show_ip_route = client.cmd(
    tgt="nrp1",
    fun="nr.cli",
    arg=["show ip route"],
    kwarg={"ntfsm": True},
)

# same as - salt nrp1 nr.task nornir_napalm.plugins.tasks.napalm_get getters='["facts"]'
parse_napalm_get_facts = client.cmd(
    tgt="nrp1",
    fun="nr.task",
    arg=["nornir_napalm.plugins.tasks.napalm_get"],
    kwarg={"getters": ["facts"]}
)

# same as - salt nrp1 nr.cli "show version" plugin=pyats parse=True
parse_pyats_geneie_show_version = client.cmd(
    tgt="nrp1",
    fun="nr.cli",
    arg=["show version"],
    kwarg={"plugin": "pyats", "parse": True}
)

# same as - salt nrp1 nr.cli "show clock"  run_ttp="{{ time }} {{ zone }} {{ weekday }} {{ month }} {{ day }} {{ year }}"
parse_ttp_inline_show_clock = client.cmd(
    tgt="nrp1",
    fun="nr.cli",
    arg=["show clock"],
    kwarg={
        "run_ttp": "{{ time }} {{ zone }} {{ weekday }} {{ month }} {{ day }} {{ year }}"
    }
)

# same as - salt nrp1 nr.cli run_ttp="ttp://misc/Netmiko/cisco.iosxr.cfg.interface.txt" FC=xr
parse_ttp_templates_xr_interface_cfg = client.cmd(
    tgt="nrp1",
    fun="nr.cli",
    kwarg={
        "run_ttp": "ttp://misc/Netmiko/cisco.iosxr.cfg.interface.txt",
        "FC": "xr"
    }
)
```
</details>

## Using NETCONF with Openconfig YANG model to create loopback interface

This example demonstrates how to create Loopback555 interface on Cisco IOS-XE, IOS-XR and NX-OS
devices using NETCONF with Openconfig YANG model utilizing Nornir-Salt Ncclient plugin
`transaction` feature.

<details><summary>GIF - nr.nc demo</summary>
<img src="nr_nc_openconfig_intf_example.gif">
</details>

<details><summary>Commands used in demonstration</summary>

```
salt nrp1 nr.cfg_gen filename="salt://rpc/oc_interface.xml"
salt nrp1 nr.nc transaction config="salt://rpc/oc_interface.xml"
salt nrp1 nr.cli "show int description | inc 555
```
</details>

<details><summary>RPC Jinja2 template content</summary>

NXOS requires loopback name to be `lo555` while IOSXE and IOSXR expect `Loopback555`, below template
conditionals account for that by checking host's Nornir inventory `platform` attribute.

```
<nc:config xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0">
  <interfaces xmlns="http://openconfig.net/yang/interfaces" nc:operation="merge">
    <interface>
{% if host.platform == "cisco_ios" or host.platform == "cisco_xr" %}
      <name>Loopback555</name>
{% elif host.platform == "nxos_ssh" %}
      <name>lo555</name>
{% endif %}
      <config>
        <type xmlns:ianaift="urn:ietf:params:xml:ns:yang:iana-if-type">
            ianaift:softwareLoopback
        </type>
        <description>Configured by Salt-Nornir using NETCONF</description>
{% if host.platform == "cisco_ios" or host.platform == "cisco_xr" %}
        <name>Loopback555</name>
{% elif host.platform == "nxos_ssh" %}
        <name>lo555</name>
{% endif %}
        <enabled>true</enabled>
      </config>
    </interface>
  </interfaces>
</nc:config>
```
</details>

## Using nr.event runner to view tasks progress

Sensible jobs execution progress is something that SaltStack is lacking due to the
distributed design architecture it is based upon. Salt-Nornir `nr.event` runner
created to help to address Nornir tasks execution progress monitoring. This
demonstrations show how to use `nr.event` runner `logs` and `bars` monitoring
modes. Additionally, `raw` mode exists to display task progress events as is.

<details><summary>GIF - salt-run nr.event demo</summary>
<img src="salt_nornir_event_progress.gif">
</details>

<details><summary>Commands used in demonstration</summary>

```
salt "nrp*" nr.cli "show version" "show clock" "show ip int brief" "show ntp status" event_progress=True
salt-run nr.event
salt-run nr.event progress=bars
ctrl+z - to stop salt-run nr.event loop gracefully
```
</details>
