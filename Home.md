# MGH Home Lab

**Project 02 · Violet Relay Studio · Architecture stage**

The goal is to open files at MGH from an authorized travel device, even when the workstation is off. When files aren’t enough, use Moonlight to work on the workstation over the same private network. The VPN is private; this wiki is public. No hardware or software has been deployed or tested yet.

## Two separate paths

- **Files:** Travel device → encrypted tunnel → wired Raspberry Pi 4 → dedicated NAS share. The Pi routes the traffic; the workstation can stay off.
- **Desktop:** Moonlight on the travel device → encrypted tunnel → Sunshine on the workstation. Sunshine captures and encodes on the workstation, not on the Pi. With VPN clients on both endpoints the stream may connect directly; the Pi is only in that path if it routes to the workstation.

## Tunnel choice

Start with [Tailscale subnet routing](https://tailscale.com/docs/features/subnet-routers). Advertise only the NAS host and allow only the required service. Don’t enable an exit node for this use. Tailscale has an open-source client and a free Personal plan, but its hosted coordination service is proprietary; verify eligibility before use.

[WireGuard](https://www.wireguard.com/) is the open-source self-hosted alternative. Use separate client keys and narrowly scoped routes. A typical home IPv4 setup needs a reachable endpoint and one UDP VPN port; carrier-grade NAT can rule that out. Never forward the NAS, SMB, workstation desktop, or Sunshine administration to the public internet.

## Remote desktop

[Sunshine](https://github.com/LizardByte/Sunshine) runs on the workstation; [Moonlight](https://moonlight-stream.org/) runs on the travel device. Pair locally, then connect through the private network. Keep UPnP off and the administration interface local. Use file transfer instead of screen capture for original render output.

## Before relying on it away from MGH

1. From cellular or another network, open a known file while the workstation is off. Transfer a sample render and verify its checksum.
2. Confirm unauthorized devices cannot connect and the travel account cannot reach admin pages or unrelated hosts. Use MFA, separate NAS credentials, and a limited share.
3. Test the desktop at 1080p first, and note home upload speed, latency, dropped frames, and whether the connection is direct or relayed. Test Windows lock, display sleep, normal lid behavior, and restart independently. Don’t disable the lock or rely on automatic sign-in.
4. Verify recovery after a planned restart and keep an independent backup. Never publish addresses, real network diagrams, keys, or pairing PINs here.

## Camera shelf

[Eyes for Chop](Eyes-for-Chop) starts with a tiny live coffee cam. It also compares ways to see a fireplace, cooktop, oven, and dishwasher without modifying appliances.

## Project tracking

Use real repository issues and three board states: **To Do**, **In Progress**, and **Done**. Leave the board empty until implementation starts. Add **Tested and Verified** only after repeatable checks exist.

[Full architecture and acceptance checklist](https://github.com/tejas-adg/mgh-home-lab/blob/main/docs/Home-Lab-Plan.md) · [Repository](https://github.com/tejas-adg/mgh-home-lab)