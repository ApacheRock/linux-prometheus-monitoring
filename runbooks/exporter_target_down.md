#Runbook: ExporterTargetDown (node_exporter ^ne dostypen)
#1 problem alert
Prometheus ^ne moget nolychit metriki ot 'node_exporter' (port 9100)
flag connection refused /or/ i/o timeout
#2 diagnostika L1
proverka ICMP L3 : ping -c 4 <IP-HOSTA>
proverka porta L4 : ss -tulnp | grep 9100
proverka slygb L7 : systenctl status node_exporter
prosmotr logov : journalctl -u node_exporter -n 20 --no-pager
#3
Vostanovlenie
perezapysk slygb: sudo systemctl restart node_exporter
proverka metriki: curl -s http://localhost:9100/metrics | head -n 5
pri povtornom padenii :('status=1/FAILURE')-prilogit itog "journalctl" v tilet & peredati na L2
