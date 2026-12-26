# POD-1 Public — Codespaces + Containerlab
Topology: spine(RR) - dist(VTEP) - access1/access2(VTEP) - host1/host2
OSPF underlay, iBGP EVPN overlay AS65000, VXLAN VNI 10010, tenant 172.16.1.0/24

## In GitHub Codespaces terminal
1. Create blank codespace: https://github.com/codespaces (New codespace, blank template)
2. Upload this pod1-containerlab folder (drag into VS Code explorer) OR unzip if sent as zip.
3. Install containerlab:
   bash -c "$(curl -sL https://get.containerlab.dev)"
4. Deploy:
   cd pod1-containerlab
   sudo containerlab deploy -t pod1.clab.yml
5. Validate:
   docker exec -it clab-pod1-public-spine vtysh -c "show ip ospf neighbor"
   docker exec -it clab-pod1-public-spine vtysh -c "show bgp l2vpn evpn summary"
   docker exec -it clab-pod1-public-access1 vtysh -c "show bgp l2vpn evpn"
   docker exec -it clab-pod1-public-host1 ping -c 3 172.16.1.12
6. Screenshots: topology deploy output, OSPF neighbor, EVPN summary, host ping.
7. Destroy when done (save free hours):
   sudo containerlab destroy -t pod1.clab.yml
   Then stop codespace at github.com/codespaces
