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
## Docker & Exit CODES
- docker ps -a
- docker logs --tail 20 node-exporter
-Exit CODES 
137: sigkill oom killer / kill -9
143: sigTERM (docker stop)
HTTP
403: forbidden (net prav)
502: bad gateway (down backand)
503: restart workerov
504: zavisanie backand
401: nevern token
404: nevern URL || zapisi v konfuge
200: server rabotaet daet danie metrici
-Exit CODES 
0: yspex zavershenie,vixod bez oshibok
1: oshibka prilogenia-opechatka v konfuge,neverniy flag,net faila---pereiti v docker log / journalctl
126/127: net prav/ ne naidena komanda,net bita +x || nevern pyti k benarnuky --- proveriti ls -l & ENTRYPOINT / ExecStart
130(127+2) : prervano s klaviatyri , bazavoe prerivanie operatorom
255: sboi skripta/obriv ---smotreti polnii vivod docker logs

