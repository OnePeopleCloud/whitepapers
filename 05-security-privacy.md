# Security & Privacy

**One People Commons Whitepaper**

Status: Living Document | Last Updated: February 2026

---

## Protecting What Matters

Security and privacy are not features bolted onto the One People network after the fact. They are foundational -- woven into every layer of the system from the ground up. In a world where data breaches, surveillance, and cyberattacks are routine, One People takes a fundamentally different approach: assume that threats are real, design for them from the start, and give people genuine control over their own information.

This whitepaper explains how One People protects communities, in plain language.

## Privacy by Design

Most digital platforms collect as much data about you as possible and then try to protect it (often poorly). One People flips this model: **if data is never collected in the first place, it cannot be stolen, leaked, or misused.**

### You own your data

In the One People ecosystem, your personal data stays under your control. There is no central database of user information. No company profile tracking your habits. Your files, messages, and activity are encrypted on your device before they ever touch the network. Only you hold the keys.

When you interact with services on the network, you share only what is necessary for that specific interaction -- and nothing more.

### End-to-end encryption everywhere

Every communication on the One People network is encrypted from your device to the recipient's device. No one in between -- not the network, not node operators, not anyone -- can read your messages, see your files, or monitor your activity. This is not optional. It is how the system works by default.

### No surveillance business model

One People has no advertising. No data harvesting. No tracking. The network is funded by the value it creates for communities, not by selling your attention or personal information to the highest bidder. When there is no financial incentive to spy on users, privacy becomes natural rather than adversarial.

## Zero-Knowledge Proofs: Proving Without Revealing

One of the most powerful privacy technologies in the One People toolkit is called a zero-knowledge proof. The concept is simpler than it sounds.

Imagine you need to prove you are over 21 to enter a venue. Today, you show your entire ID -- your name, address, date of birth, photo, ID number. The venue learns far more about you than they need to. A zero-knowledge proof is like being able to prove "I am over 21" without revealing your name, your exact age, or anything else. The proof is mathematically certain, but your privacy is preserved.

One People uses zero-knowledge proofs throughout the ecosystem:

- **Identity verification**: Prove you are who you say you are without exposing personal details.
- **Transaction privacy**: Verify that a payment is valid without revealing the amount, sender, or recipient to the network.
- **Computing integrity**: Prove that a computation was performed correctly without revealing the underlying data.

This technology lets the network maintain trust and security while keeping personal information private. It is one of the reasons the distributed computing network (described in our [computing whitepaper](04-distributed-computing.md)) can verify work without compromising anyone's data.

## Hardware-Rooted Security

Software can be hacked. Passwords can be stolen. But security that starts in the hardware itself is much harder to compromise.

Every One People node contains a dedicated security chip -- a tamper-resistant piece of hardware whose sole job is to protect cryptographic keys and verify the integrity of the system. This chip can prove, with mathematical certainty, that the node is running genuine, unmodified software. If someone tries to tamper with a node, the security chip detects it.

This is called hardware attestation, and it provides a foundation of trust for the entire network. When nodes verify each other, they are not just checking software -- they are verifying that the hardware itself has not been compromised.

### Defense through diversity

One People supports nodes built on multiple processor architectures from different manufacturers in different countries. This is a deliberate security strategy. If a vulnerability is discovered in one type of hardware, it affects only a fraction of the network. No single manufacturer, no single country, and no single supply chain can compromise the whole system.

This diversity -- combined with continuous monitoring and cross-verification between nodes -- makes the network exceptionally difficult to attack at scale.

## Post-Quantum Readiness

Quantum computers are a new type of computer that, when they become powerful enough, could break many of the encryption methods used today. Current quantum computers are not yet capable of this -- experts estimate that meaningful cryptographic threats are likely a decade or more away. But data encrypted today could be stored by adversaries and decrypted in the future when quantum computers mature. This is called a "harvest now, decrypt later" attack.

One People takes this future threat seriously today.

The network uses post-quantum cryptographic algorithms -- mathematical approaches that are designed to resist attacks from both classical and quantum computers. These algorithms have been standardized by the U.S. National Institute of Standards and Technology (NIST) and represent the best current defense against future quantum threats.

By building post-quantum resistance into the system from the beginning, One People ensures that data protected today will remain protected decades from now. And because the system is designed with cryptographic agility -- the ability to swap algorithms without overhauling the entire network -- it can adapt as the field of post-quantum cryptography continues to evolve.

## Resilience Against Sophisticated Threats

One People's security model assumes that attacks will come from well-resourced, sophisticated adversaries -- not just opportunistic hackers. The network is designed to withstand:

- **Nation-state level threats**: Hardware diversity, geographic distribution, and zero-trust architecture mean no single government can compromise or shut down the network.
- **Supply chain attacks**: Multi-vendor hardware sourcing and continuous attestation make it extremely difficult to insert backdoors through the manufacturing process.
- **Network attacks**: Nodes monitor each other for suspicious behavior. If a node is compromised or starts acting abnormally, the network automatically isolates it and redistributes its workload.
- **Economic attacks**: The incentive structure is designed so that honest participation is always more profitable than cheating, and the system includes mechanisms to detect and respond to coordinated economic manipulation.

No security system is perfect. But by layering multiple independent defenses -- hardware verification, software integrity, network monitoring, cryptographic protection, and economic incentives -- One People makes successful attacks extraordinarily difficult and expensive.

## Security as a Community Effort

Ultimately, the best security comes from a community that cares about it. One People's open-source approach means that anyone can inspect the code, identify vulnerabilities, and contribute improvements. Security researchers are welcome and encouraged. Transparency is a strength, not a weakness.

The network also supports responsible disclosure and community-driven security reviews, ensuring that vulnerabilities are found and fixed through cooperation rather than exploitation.

---

## Join the Discussion

Security and privacy are too important to be designed behind closed doors. We want your input.

- Visit **[commons.onepeople.cloud](https://commons.onepeople.cloud)** to discuss security and privacy topics
- Explore the full whitepaper series on **[GitHub](https://github.com/OnePeopleCloud/whitepapers)**
- If you are a security researcher, we welcome your review and contributions

**One People. One Network. Infinite Possibilities.**
