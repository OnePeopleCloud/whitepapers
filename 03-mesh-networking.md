# Community Mesh Networking

**One People Commons Whitepaper**

Status: Living Document | Last Updated: February 2026

---

## Connecting Communities on Their Own Terms

Most people get their internet from one, maybe two providers. If that provider has an outage, raises prices, or decides your area is not profitable enough to serve, you have few options. Rural communities often have no broadband at all. And when natural disasters strike, centralized infrastructure tends to fail exactly when connectivity matters most.

One People takes a different approach: **community mesh networking**. Instead of depending on a single provider, community nodes connect directly to each other, forming a network that the community owns and operates. If one link goes down, traffic automatically routes around it. The more nodes join, the stronger and more resilient the network becomes.

## How It Works

A mesh network is a network where every device can communicate with every other device, either directly or by hopping through intermediate nodes. There is no central hub that everything depends on. This makes mesh networks naturally resilient -- losing one node or one connection does not bring down the whole system.

One People uses a layered approach with different wireless technologies, each suited to different distances and situations.

### In the home: Standard Wi-Fi

Every household already has Wi-Fi. One People nodes use your existing home Wi-Fi to connect to your router and to other nodes nearby. No special equipment is needed at this level -- just the node itself and your normal internet connection.

Range: about 30-50 meters, which covers a typical home and reaches close neighbors.

### Across the neighborhood: Wi-Fi HaLow

Wi-Fi HaLow (pronounced "halo") is a newer wireless standard designed for longer range. Operating at lower frequencies than regular Wi-Fi, it can reach up to 3.5 kilometers -- enough to cover an entire neighborhood or a small town from a single access point. It also penetrates walls and obstacles better than standard Wi-Fi, so nodes do not need clear line-of-sight to each other.

Wi-Fi HaLow uses standard internet protocols, meaning One People node software works with it without modification. The first mass-production chips for this technology are shipping now, making it the most immediately deployable option for community mesh networking.

This is the backbone of the neighborhood mesh. A cluster of homes with Wi-Fi HaLow-equipped nodes can form a self-sustaining local network that does not require any centralized infrastructure.

### Across rural distances: WiLo

WiLo combines standard Wi-Fi with LoRa, a technology designed for very long range communication at low power. LoRa signals can travel 5 to 15 kilometers, and the technology uses so little power that nodes can run on solar panels or batteries.

The trade-off is bandwidth. LoRa is not designed for streaming video or large file transfers. It is designed for reliable, low-power communication over long distances. In the One People network, WiLo serves two critical roles:

1. **Rural connectivity**: Connecting spread-out communities where nodes are kilometers apart.
2. **Disaster resilience**: When the power grid or internet goes down, LoRa-equipped nodes can still communicate essential information -- status updates, emergency alerts, coordination messages -- on minimal power.

Think of WiLo as the emergency communication backbone: it may not carry everything, but it keeps communities connected when nothing else works.

### Between community hubs: High-speed wireless backhaul

For communities that need high-bandwidth connections between neighborhood hubs -- without laying fiber optic cable -- emerging millimeter-wave technology offers a path forward. Research in sub-terahertz radio (around 140 GHz) has demonstrated wireless links that match fiber optic speeds at over 100 gigabits per second.

This technology requires clear line-of-sight between antennas (typically mounted on rooftops or towers) and is best suited for fixed point-to-point links between community hubs. While still maturing toward commercial availability, it represents a future where communities can build their own fiber-speed connections without depending on telecommunications companies to lay cable.

## The Hybrid Architecture

One People does not bet on a single technology. Instead, it layers them:

| Layer | Technology | Range | Purpose |
|-------|-----------|-------|---------|
| Home | Standard Wi-Fi | 30-50 meters | Node to router, nearby neighbors |
| Neighborhood | Wi-Fi HaLow | Up to 3.5 km | Mesh backbone, node to node |
| Rural/Emergency | WiLo (Wi-Fi + LoRa) | 5-15 km | Long range, low power fallback |
| Hub-to-Hub | Millimeter-wave (future) | 1-5 km line-of-sight | High-speed wireless backhaul |

This layered approach means:

- **Every home can participate** using standard Wi-Fi it already has.
- **Neighborhoods connect** via HaLow mesh using affordable, available hardware.
- **Rural and emergency scenarios** use LoRa for resilient low-bandwidth communication.
- **As technology matures**, high-speed wireless backhaul reduces dependence on traditional internet infrastructure.

## What This Means for Communities

### Independence from providers

Communities are no longer at the mercy of a single internet service provider. The mesh network provides an alternative path for communication and services. Even if traditional internet access is disrupted, the community network keeps working.

### Disaster resilience

When hurricanes, earthquakes, or other disasters knock out power and communication infrastructure, mesh networks built into community homes can continue operating -- especially nodes equipped with battery backup or solar power. Emergency alerts propagate through the mesh. Neighbors can coordinate response efforts. The network degrades gracefully rather than failing completely.

### Rural connectivity

Communities that have been passed over by broadband providers because they are not profitable enough to serve can build their own connectivity. A handful of Wi-Fi HaLow nodes, perhaps with LoRa links to more distant homes, can provide meaningful connectivity at a fraction of the cost of traditional infrastructure deployment.

### Growing stronger over time

Unlike centralized infrastructure that is built once and slowly deteriorates, a mesh network gets stronger as more nodes join. Each new household that runs a node adds capacity, redundancy, and coverage. The network improves organically as the community grows.

---

## Join the Discussion

Mesh networking technology is evolving quickly, and community needs vary widely. We want to hear from you.

- Visit **[commons.onepeople.cloud](https://commons.onepeople.cloud)** to share your community's connectivity challenges
- Explore the full whitepaper series on **[GitHub](https://github.com/OnePeopleCloud/whitepapers)**
- Help us design a network that works for your neighborhood, your town, your situation

**One People. One Network. Infinite Possibilities.**
