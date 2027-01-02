# 05 - AI, and Network Operations and Management (Domain 5, 10%)

The smallest domain, and the one that changed most. v2.0 asks how AI agents fit into network operations, how to write a prompt that is safe and useful, how the management models differ, and how to read SNMP, Ansible and syslog.

**v2.0 topics:** 5.1 agentic AI, 5.2 prompts for generative AI, 5.3 management approaches, 5.4 SNMP, 5.5 Ansible, 5.6 syslog.

**Sitting v1.1?** SNMP and syslog are in your Domain 4, and Ansible and generative AI in your Domain 6. Predictive AI, SDN planes, northbound and southbound APIs, REST, JSON and Terraform are v1.1 only: [06-v11-only-topics.md](06-v11-only-topics.md).

---

## 5.1 Agentic AI in network operations

| Kind | What it does | Example |
|---|---|---|
| Generative AI | Writes text or config when asked | "Draft an ACL that permits HTTPS to this server" |
| Assistant | Answers questions, often with your network's data | "Which sites lost OSPF neighbors today?" |
| **Agentic AI** | Works toward a **goal**: plans steps, uses tools, checks results, and decides the next step | "Find out why branch 12 is slow." It reads the counters, compares them with last week, tests the path, and proposes a fix |

The difference is **acting through tools over several steps**. An agent can run `show` commands, query a controller, open a ticket and, if you let it, change configuration.

### Where it helps

- Connecting alerts from many devices into one likely cause
- Gathering evidence before a person looks at it
- Checking configurations against a standard
- Drafting a change, its rollback plan and its test

### Where a person stays in charge

- **Changes need approval**, unless the action is small, reversible and agreed in advance.
- **Least privilege.** Give an agent a read-only account until it needs more, and its own account so its actions can be told apart in the logs.
- **Log everything it does**, like any other administrator.
- **Check its claims.** It can be confidently wrong, work from old data, or miss something it was never shown.

### Evaluating a recommendation

The exam description says you may have to judge output from agentic AI and digital network assistants. Use the same test every time:

1. **Does the evidence support it?** Find the line of `show` output that proves or disproves the cause it names.
2. **Does it fix the cause or hide the symptom?** Restarting OSPF does not fix a mismatched area.
3. **What else would it break?** `switchport trunk allowed vlan 30` might be offered as a way to "add" VLAN 30.
4. **Is the command real and right for this platform?**
5. **Can it be undone?**

Example. An assistant says: "The neighbors are down because of an MTU mismatch. Set `ip mtu 1400` on both routers." The output shows hello 10 on one side and hello 30 on the other. An MTU mismatch stops neighbors in Exstart, **after** hellos agree. These two never got that far. The advice is wrong: fix the hello timer.

---

## 5.2 Choosing a prompt for generative AI

Cisco lists four things to judge: **data classification, output format, persona, instructions**.

| Part | Question | Good | Poor |
|---|---|---|---|
| Data classification | Is this data allowed in this tool? | Addresses and names replaced with placeholders, secrets removed, or a tool approved for this data | A full running config with keys and SNMP strings pasted into a public chatbot |
| Output format | Will I be able to use the answer directly? | "A table with the columns interface, problem, command" | "Tell me about it" |
| Persona | What viewpoint and level? | "Act as a senior campus network engineer writing for a help desk" | Not stated |
| Instructions | Is the task exact? | The platform, the goal, the limits, and what to do when unsure | "Fix my network" |

### Poor and better

Poor:

> Here is my config, why is it broken? [full running config]

Better:

> You are a senior network engineer. Two Catalyst 9300 switches running IOS XE have a Layer 2 EtherChannel that stays down. Below is `show etherchannel summary` from both, with hostnames changed and no credentials. List the three most likely causes in order of likelihood. Return a table with columns: cause, evidence in this output, command to confirm. Do not suggest changes that interrupt other ports. If the output is not enough, say what else you need.

**When you compare two prompts in a question, check the data first.** A perfectly written prompt that leaks a password hash or customer data is the wrong choice. After that, prefer the one with a clear task, context, limits and format.

**Strip before you paste:** passwords and hashes, SNMP communities, TACACS+ and RADIUS keys, pre-shared keys, certificates, public addresses, customer names, and anything your company labels confidential.

---

## 5.3 Network management approaches

| Approach | How a change happens | Strong point | Weak point |
|---|---|---|---|
| **Device-based** | Log in to each box | Nothing else needed. Works when everything else is down | Slow, and the boxes drift apart |
| **Controller-based** | Define policy once on a controller, and it configures the devices | One view, consistent settings, health data | The controller is a system to run and protect |
| **Cloud-based** | The same idea, but the controller is a vendor's service | No servers on site. Good for many small sites | Needs internet to manage. Subscription |
| **Automation-based** | Scripts and playbooks apply changes to many devices | Fast, repeatable, mixes vendors | Someone must write and test them. A mistake spreads just as fast |
| **Infrastructure as code** | The wanted state lives in version-controlled files. A pipeline applies it | Review, history, rollback, rebuild from nothing | Needs discipline. Hand edits cause drift |

Automation and infrastructure as code overlap. A script that adds a VLAN is automation. When the **files in the repository are the source of truth**, and changes go through review before they are applied, it is infrastructure as code.

Match the clue to the answer:

| Clue | Approach |
|---|---|
| Forty small shops, no IT staff on site, central team | Cloud-based |
| One large campus, data must stay on site, one policy | Controller-based |
| Same change on 200 mixed-vendor switches tonight | Automation |
| "Who changed this, when, and who approved it?" | Infrastructure as code |
| WAN is down and you need the router | Device-based, through the console |

If a cloud controller is unreachable, the devices normally keep forwarding with their last configuration. You lose management, not the network.

---

## 5.4 SNMP

| Part | Role |
|---|---|
| Manager | The monitoring system. It asks and listens |
| Agent | Software on the device. It answers and alerts |
| MIB | The tree that names everything the agent can report |
| OID | One address in that tree, such as the input byte counter of an interface |

| Message | From | Port | Acknowledged |
|---|---|---|---|
| Get, GetNext, GetBulk | Manager | UDP 161 | The reply is the answer |
| Set | Manager | UDP 161 | Yes. It changes the device |
| **Trap** | Agent | UDP 162 | **No.** If it is lost, no one knows |
| **Inform** | Agent | UDP 162 | **Yes.** It is sent again until answered |

Informs are safer and cost more memory, because the agent keeps them until they are acknowledged.

| Version | Security |
|---|---|
| v1, v2c | A community string in clear text |
| v3 `noAuthNoPriv` | Username only |
| v3 `authNoPriv` | Authenticated, not encrypted |
| v3 `authPriv` | Authenticated and encrypted. Use this one |

```
snmp-server group NMS v3 priv
snmp-server user monitor NMS v3 auth sha AuthPass123 priv aes 128 PrivPass123
snmp-server host 10.10.50.60 version 3 priv monitor
snmp-server enable traps
```

**Polling and traps work together.** Polling draws the graph. Traps tell you at once. A device that loses power usually cannot send a trap about it, so polling is what notices.

---

## 5.5 Running commands with Ansible

v1.1 asked you to recognize Ansible. v2.0 says **use** it to execute commands.

Ansible runs on a control node and reaches devices over SSH. **Nothing is installed on the devices.**

```yaml
# inventory.yml
all:
  children:
    access:
      hosts:
        sw1: { ansible_host: 10.10.99.11 }
        sw2: { ansible_host: 10.10.99.12 }
      vars:
        ansible_connection: ansible.netcommon.network_cli
        ansible_network_os: cisco.ios.ios
        ansible_user: automation
        ansible_become: true
        ansible_become_method: enable
```

```yaml
# syslog-and-check.yml
- name: Set the syslog server and check it
  hosts: access
  gather_facts: false
  tasks:
    - name: Configure the syslog server
      cisco.ios.ios_config:
        lines:
          - logging host 10.10.50.50
        save_when: modified

    - name: Read it back
      cisco.ios.ios_command:
        commands:
          - show running-config | include logging host
      register: result

    - name: Show it
      ansible.builtin.debug:
        var: result.stdout_lines
```

Run it with `ansible-playbook -i inventory.yml syslog-and-check.yml`.

| Word | Meaning |
|---|---|
| Inventory | The devices and their groups |
| Play | Which hosts, and the list of tasks |
| Task | One call to one module |
| Module | The unit that does the work |

| Module | Use |
|---|---|
| `cisco.ios.ios_command` | Run `show` commands and keep the output. Does not enter config mode |
| `cisco.ios.ios_config` | Send configuration lines |
| `cisco.ios.ios_vlans` and similar | Describe the wanted state of one feature |

### What catches people

- **`ios_config` does not save by default.** `save_when` defaults to `never`. After a reload the change is gone. Use `modified`, `changed` or `always`.
- Lines under an interface need `parents: interface GigabitEthernet1/0/5`. Without it they are sent in global configuration mode.
- Write commands in **full**. The module compares your line with the running config, and `int gi1/0/5` never matches, so it reports a change every run.
- **Idempotent** means a second run changes nothing. The recap should then say `changed=0`.
- YAML uses spaces, never tabs, and the indentation carries meaning.
- Keep passwords in Ansible Vault, not in the inventory.

```
PLAY RECAP
sw1 : ok=3  changed=1  unreachable=0  failed=0
sw2 : ok=0  changed=0  unreachable=1  failed=0
```

`unreachable` is a connection problem: address, SSH or credentials. `failed` means it connected and the task went wrong. Here sw2 was never touched, so the two switches now differ.

---

## 5.6 Syslog

```
*Jan 14 09:12:04.511: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/7, changed state to down
```

| Piece | Value |
|---|---|
| Timestamp | `*Jan 14 09:12:04.511`. The `*` means the clock is not authoritative: never set, or never synchronized. A `.` means it was, but NTP is not synchronized now |
| Facility | `LINEPROTO`: the part of the system that spoke |
| Severity | `5` |
| Mnemonic | `UPDOWN` |
| Text | The rest |

| Level | Name | Example |
|---|---|---|
| 0 | Emergency | System unusable |
| 1 | Alert | Act now |
| 2 | Critical | Hardware trouble |
| 3 | Error | `%LINK-3-UPDOWN` |
| 4 | Warning | `%PM-4-ERR_DISABLE` |
| 5 | Notification | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I` |
| 6 | Informational | ACL log hits, `%SEC-6-IPACCESSLOGP` |
| 7 | Debug | `debug` output |

**Lower is worse, and a level includes everything below its number.** `logging trap warnings` sends 0 to 4, so it does **not** send `%LINEPROTO-5-UPDOWN`. If the server misses interface changes, this is the usual reason.

```
service timestamps log datetime msec localtime show-timezone
logging buffered 64000 informational
logging console warnings
logging host 10.10.50.50
logging trap notifications
logging source-interface loopback0
```

| Destination | Command | Note |
|---|---|---|
| Console | `logging console` | On by default. Too much output slows the console |
| Terminal (SSH) | `terminal monitor` | Needed per session, or you see nothing |
| Buffer | `logging buffered` | `show logging`. Lost on reload |
| Server | `logging host` | UDP 514, survives the device |

There are two meanings of **facility**. In the message body it is the IOS component, such as LINEPROTO or OSPF. In the syslog packet it is a category for the server to sort by, and Cisco IOS sends `local7` unless you change it with `logging facility`.

---

## Terms to know

- **Agentic AI** - works toward a goal over several steps, using tools and checking its own results
- **Data classification (prompts)** - whether the data is allowed in this AI tool, the first thing to check
- **Persona (prompts)** - the role and audience you give the AI, which sets depth and wording
- **Infrastructure as code** - reviewed, version-controlled files are the source of truth for the network
- **Cloud-based management** - the controller is a vendor service, and sites need no servers
- **SNMP trap** - an alert from the agent that is not acknowledged, so a lost one goes unnoticed
- **SNMP inform** - an alert the manager must acknowledge, sent again until it does
- **SNMPv3 authPriv** - the level with both authentication and encryption
- **Idempotent** - running the task again changes nothing when the device is already right
- **save_when** - the ios_config option that saves the config, set to never by default
- **Syslog severity** - 0 to 7 where lower is worse, and a level includes every lower number
- **Syslog facility** - the part of the system a message came from, such as LINEPROTO or OSPF

---

## Quick self-test

1. What makes an AI system agentic, not just generative?
2. Two prompts ask for the same fix. One is detailed and includes the live TACACS+ key. The other is shorter and sanitized. Which do you choose?
3. A playbook worked, and after a power cut the change was gone. Why?
4. The syslog server never shows link changes, but the switch does. `logging trap warnings` is set. Fix?
5. Trap or inform: which one can be lost without anyone noticing?

<details>
<summary>Answers</summary>

1. It works toward a goal over several steps, using tools and checking results.
2. The sanitized one. Data classification comes first.
3. `ios_config` does not save unless `save_when` is set.
4. `logging trap notifications` (level 5).
5. Trap.

</details>

---

## References

- **[📖 Cisco: the modern CCNA](https://learningnetwork.cisco.com/s/blogs/a0DQO00000616W92AI/steps-to-the-future-the-modern-ccna)** - why troubleshooting and AI moved into the exam
- **[📖 Ansible: cisco.ios.ios_config](https://docs.ansible.com/ansible/latest/collections/cisco/ios/ios_config_module.html)** - parents, save_when and matching rules
