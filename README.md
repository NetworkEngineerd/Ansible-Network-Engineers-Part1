# Get Started with Ansible for Network Automation

*Follow the five-minute video step by step. Read the software version on two Arista switches, then create VLAN 100 and verify the result.*

**Network Engineerd**

## The hook · 0:00–0:18

Imagine configuring the same VLAN on fifty switches. You could open fifty SSH sessions, type the same commands and hope you didn’t miss a switch. Or you could write down what the configuration should look like and let Ansible work out which switches need a change.

We’ll start with two. Keep this guide open next to your terminal and pause the video at each timestamp. The most useful test comes at the end, when you run the same playbook twice.

## How Ansible works · 0:18–0:45

The **control node** is where you install Ansible, store your files and run playbooks. Routers, switches and firewalls are **managed nodes**. In this lab, the control node connects to two Arista EOS switches over SSH. Ansible is agentless, so there’s nothing to install on either switch.

Use an isolated lab with two independent EOS switches (physical or cEOS), a shared lab login authorized to enter enable mode and configure VLANs, and an unused VLAN ID. Take a lab snapshot or back up both configurations first. This exercise creates a Layer 2 VLAN only. It won’t assign ports or create a gateway.

The addresses `192.0.2.11` and `192.0.2.12` are documentation examples. **Replace them throughout with your actual management addresses.** If you use Containerlab, run `containerlab inspect` on the lab host to find them.

## Step 1. Install Ansible · 0:45–1:20

You can follow along on Linux, macOS or Windows with the Windows Subsystem for Linux. The installation commands below assume Ubuntu 24.04, including Ubuntu running inside WSL.

Open a terminal and install the tools in a Python virtual environment. This keeps the lab dependencies separate from Ubuntu’s system packages.

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip openssh-client
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
python -m pip install ansible ansible-pylibssh
mkdir -p ~/network-automation
cd ~/network-automation
ansible --version
ansible-galaxy collection list
```

The full Ansible package includes both network collections we need. Look for `arista.eos` and `ansible.netcommon` in the list. The first provides the EOS modules we’ll use. The second provides the network CLI connection. If either is missing, run this once.

```bash
ansible-galaxy collection install arista.eos ansible.netcommon
```

When you open a new terminal, run the `source` and `cd` commands again. You can skip the installation.

## Step 2. Build your inventory · 1:20–2:00

Create `inventory.yml` in your project directory. If you’re using Nano, run `nano inventory.yml`, paste the block below, press Ctrl+O and Enter to save, then Ctrl+X to exit. Use the same process for the two playbooks. Keep the spaces in the YAML and avoid tabs.

```yaml
---
leaves:
  hosts:
    leaf1:
      ansible_host: 192.0.2.11
    leaf2:
      ansible_host: 192.0.2.12
  vars:
    ansible_connection: ansible.netcommon.network_cli
    ansible_network_os: arista.eos.eos
    ansible_user: automation
    ansible_become: true
    ansible_become_method: enable
```

Change `automation` to your lab username. The names `leaf1` and `leaf2` are aliases. We can target either alias individually or use `leaves` to reach both. Everything under `vars` applies to the whole group.

Here’s how to read the connection settings. `ansible_host` tells Ansible where to connect. `network_cli` opens a CLI session over SSH, and `arista.eos.eos` tells Ansible which platform to expect. The two `become` settings request privileged access through EOS enable mode.

Keep plaintext passwords out of the inventory. We’ll use a password prompt in this lab. Ansible Vault is an option for storing encrypted credentials.

## Step 3. Validate your inventory · 2:00–2:25

Check how Ansible reads the inventory.

```bash
ansible-inventory -i inventory.yml --graph
```

You should see both switches under `@leaves`. This check runs locally. We still need to verify SSH.

### Check SSH and account permissions

From Ubuntu, connect to the first switch. Verify the SSH host key fingerprint against a trusted lab source before accepting it.

```bash
ssh automation@192.0.2.11
```

At the EOS prompt, enter enable mode if needed, then run these commands.

```text
show hostname
show version
show vlan id 100
```

Record the hostname and EOS version. Confirm that VLAN 100 is absent. Exit back to Ubuntu and repeat for the second switch with `ssh automation@192.0.2.12`.

**If VLAN 100 exists on either switch, stop here.** Pick a VLAN ID that’s free on both and substitute it in the remaining steps. The playbook can rename an existing VLAN with the same ID.

## Step 4. Create your first playbook · 2:25–3:05

A playbook is a YAML file that tells Ansible what to do. Here, `hosts: leaves` selects both switches and `tasks` lists the work in order.

Create `facts.yml`. Our first task asks each switch for a small set of facts. The second prints one value you can compare with the CLI.

```yaml
---
- name: Read switch facts
  hosts: leaves
  gather_facts: false
  tasks:
    - name: Collect EOS facts
      arista.eos.eos_facts:
        gather_subset:
          - min
      register: eos_info

    - name: Show EOS version
      ansible.builtin.debug:
        var: eos_info.ansible_facts.ansible_net_version
```

Why set `gather_facts: false` in a playbook that collects facts? That line skips Ansible’s automatic fact gathering. We explicitly call the EOS module and store its result in `eos_info`. Reading the result directly also works when automatic injection of fact variables is disabled.

## Step 5. Run the playbook · 3:05–3:30

The `-i` option points to your inventory. The first command checks the syntax locally. The second uses `--ask-pass` to prompt for the SSH password and runs both tasks.

```bash
ansible-playbook -i inventory.yml facts.yml --syntax-check
ansible-playbook -i inventory.yml facts.yml --ask-pass
```

Enter the SSH password when prompted. If your switches require a separate enable password, append `--ask-become-pass` to every playbook command that connects to them. Keep both passwords out of your files.

Compare each printed version with your notes. Here’s an illustrative recap with extra columns omitted.

```text
leaf1 : ok=2  changed=0  unreachable=0  failed=0
leaf2 : ok=2  changed=0  unreachable=0  failed=0
```

Both tasks succeeded on both switches. If either switch failed or returned an unexpected version, resolve that before continuing.

## Step 6. Automate VLAN 100 · 3:30–4:05

At the EOS CLI, you’d enter configuration mode, select VLAN 100 and give it a name. With Ansible, describe the result you want in `vlan.yml`.

```yaml
---
- name: Deploy VLAN
  hosts: leaves
  gather_facts: false
  tasks:
    - name: Create Corporate VLAN
      arista.eos.eos_vlans:
        config:
          - vlan_id: 100
            name: CORPORATE
        state: merged
      register: vlan_result

    - name: Show proposed or applied EOS commands
      ansible.builtin.debug:
        var: vlan_result.commands
```

With `state: merged`, Ansible creates VLAN 100 if it’s missing or updates its name if necessary. It leaves unrelated VLANs alone. The second task prints the commands returned by the module so you can find them easily in the verbose output.

```bash
ansible-playbook -i inventory.yml vlan.yml --syntax-check
ansible-playbook -i inventory.yml vlan.yml --ask-pass --check -v
```

**Check mode still connects to both switches.** It reads their current configuration and predicts the changes without sending configuration commands. The `-v` flag adds detail. For each switch, look for a command list like this one.

```text
"vlan_result.commands": [
    "vlan 100",
    "name CORPORATE"
]
```

A preview can report `changed=1` even though nothing was applied. Check both hostnames and both command lists. If you see unexpected commands, stop and investigate. You can run `show vlan id 100` on each switch to confirm the VLAN is still absent.

## Step 7. Deploy and check idempotence · 4:05–4:35

Once the preview matches your plan, remove `--check` and keep verbose output. This command targets **both lab switches**.

```bash
ansible-playbook -i inventory.yml vlan.yml --ask-pass -v
```

At the EOS prompt on each switch, verify the change.

```text
show vlan id 100
```

You should see VLAN 100 named `CORPORATE`. Back on Ubuntu, repeat the same deployment command.

```bash
ansible-playbook -i inventory.yml vlan.yml --ask-pass -v
```

Compare the two recaps. These examples assume VLAN 100 was initially absent on both switches.

```text
First run
leaf1 : ok=2  changed=1  unreachable=0  failed=0
leaf2 : ok=2  changed=1  unreachable=0  failed=0

Second run
leaf1 : ok=2  changed=0  unreachable=0  failed=0
leaf2 : ok=2  changed=0  unreachable=0  failed=0
```

Why one change when you saw two CLI commands? Ansible counts changed tasks. The VLAN task issued both commands. The debug task only printed them.

The second run shows **idempotence**. Ansible checked the same request against the current configuration and found nothing left to change. If one switch still reports a change, compare its command list with the VLAN name you saw in EOS.

**Decide what to keep.** This playbook updates the running configuration. If you want the change to survive a reboot, review all pending changes on each lab switch before running `copy running-config startup-config`. That command saves the entire running configuration. To reset a disposable lab instead, restore your starting snapshots.

## Best practices · 4:35–5:00

Keep your playbooks in Git, protect stored credentials with Ansible Vault and test every change in a lab. As you move beyond this two-switch exercise, start with one device. For example, add `--limit leaf1` to the preview command.

```bash
ansible-playbook -i inventory.yml vlan.yml --ask-pass --check -v --limit leaf1
```

Keep the limit in place for the first deployment, verify the result on that switch, then expand to the group.

**Which vendor are you automating first?** Tell me in the comments and subscribe to **Network Engineerd** on YouTube for more networking, cloud and automation walkthroughs.

---

### Troubleshooting while you follow along

- **No hosts matched.** Run the inventory graph again. Check that the play targets `leaves` and that your limit matches an alias exactly.
- **SSH times out.** Try manual SSH from the same Ubuntu terminal. Check the management address, route and TCP port 22 before editing YAML.
- **SSH works but enable fails.** Test `enable` manually with the same account. Confirm authorization and add `--ask-become-pass` if EOS prompts for a second password.
- **Ansible can’t find a module.** Reactivate the virtual environment and run `ansible-doc arista.eos.eos_vlans`. If the module is missing, revisit the collection installation in Step 1.
- **Every run reports a change.** Compare `vlan_result.commands` with the current VLAN name and ID. Check whether another tool is rewriting the same configuration before you run it again.

### Official Ansible references

[Installing Ansible](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html) · [EOS connection options](https://docs.ansible.com/projects/ansible/latest/network/user_guide/platform_eos.html) · [EOS facts](https://docs.ansible.com/projects/ansible/latest/collections/arista/eos/eos_facts_module.html) · [EOS VLANs](https://docs.ansible.com/projects/ansible/latest/collections/arista/eos/eos_vlans_module.html) · [Check and diff modes](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)
