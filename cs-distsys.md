
# Distributed systems explained

Beyond [cybersecurity concerns](cs-infosec-compliance.md), [management issues](cs-mgmt.md), and [enterprise-scale business approaches](cs-distsys-enterprise.md), distributed systems have other issues at scale.

## Making many computers synchronized

One of the issues is the task of making many computers work as one.

The least troublesome approach is to have a distributed set of computing resources:

1. Have at least two big computers that do the heavy lifting as distinctive nodes on a network.
2. Have a smaller computer monitor those two computers, such as an [embedded system](cs-embedded.md).
3. Get a "load balancer" that uses the system monitoring data to relay incoming requests to a free node based on the monitor's data.

Naturally, the [network](cs-networks.md) requirements can become otherworldly complicated with the extra signal processing. They often require special tools to monitor everything simply because there's no way to properly use a cable tester or toner probe.

In large implementations like industrial control systems (ICS), there are additional needs:

- Programmable logic controllers (PLCs) are necessary to regulate flow or trigger actions based on met conditions (e.g., the molten steel has reached a specific temperature).
- A supervisory control and data acquisition (SCADA) system operates as a centralized system to maanger everything.
- Frequently, the controls travel warehouse-sized distances, so they need long-distance WAN capability as well.

And, all of these things require redundancy, so double the systems just to be safe. Add some control systems to monitor the redundant systems as well.

- Large-scale [enterprise-grade](cs-distsys-enterprise.md) software must also be maintained by [large-scale entities](groups-large.md), so their service is counter-intuitively *more* likely to fall apart. This is why [open-source](legal-ip-floss.md) is so important.

Redundancy is a common necessity in all distributed systems, but it comes with extra things to keep in mind.

- These redundancies implement in various ways:
  - One central source for something, with multiple other systems referencing it at once (i.e., redundant requests).
  - Multiple instances of similar-enough implementations like containers or disk images (i.e., redundant design).
  - Multiple sources of similar-ish things like versions for various uses (e.g., software repositories).
- The answer to this is to interpret the paradigm of "self time" versus "common time".
  - The solo actions that have nothing else associated are, effectively, *not* networked.
  - However, anything that associates to another component that is shared needs to have multiple plans in place:
    1. What happens if the resource times out?
    2. What happens if the resource disappears or moves without a proper redirect?
    3. What happens when the resource is being used by something else?

By abstracting the resources, all sorts of strange combinations can arise that use computing resources:

- The traditional model is to treat each device as its own separate thing:
  - Computer 1 has Processor1, Storage1, Memory1, and Storage1
  - Computer 2 has Processor2, Storage2, Memory2, and Storage2
- But, you can also have a converged, [virtualized](cs-distsys-vm.md) system:
  - Computer 1 has now created VM1, VM2, and VM3, all using the same infrastructure underneath.
- Or, you can have a disaggregated model:
  - Computer 1 and 2 use the same storage but have different processors, memory, and network, and they produce VM1, VM2, and VM3.
- Lastly, you could have a hyperconverged model, where resources are then combined and then disaggregated.

If the resources exist, they can be aggregated and then composed.

- Since every system is abiding by similar-enough [protocols](cs-standards.md), this is far easier than it sounds to the outsider looking at it.
- However, since everything becomes an abstracted black box, this requires plenty of technical understanding to know how things go wrong.
- Even the language to *describe* the issues becomes difficult with all the abstraction layers, since everything has one or more physical interfaces, virtual interfaces, and representations.

Traffic moves east/west inside converged and virtualized systems, and then moves north/south outside of those systems.

## More information

Giant piles of things:

- [awesome-distributed-systems](https://github.com/rShetty/awesome-distributed-systems)
- [distributed-systems](https://github.com/brunohenrique/distributed-systems)
