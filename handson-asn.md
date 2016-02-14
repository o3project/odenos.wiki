```bash
cd odenos/apps/mininet_examples/single_network_control
./start_odenos.sh restart
./start_mininet.py
```

```bash
cd ~/odenos ; 
./odenos start -c  ~/odenos/apps/mininet_examples/single_node_control/odenos.conf
./apps/mininet_examples/single_node_control/start_mininet.py
```

```bash
curl -w "$FORMAT" http://localhost:10080/systemmanager/components/network1 -X PUT -d '{"type": "Network", "id": "network1"}'
curl -w "$FORMAT" http://localhost:10080/systemmanager/components/ofd -X PUT -d '{"type": "OpenFlowDriver", "id": "ofd"}'
curl -w "$FORMAT" http://localhost:10080/systemmanager/connections -X POST -d '{"id": "conn3", "type": "LogicAndNetwork", "connection_type":"original", "logic_id": "ofd", "network_id":"network1"}'
```

```bash
curl -w "$FORMAT" http://localhost:10080/network1/flows -X POST -d '{"owner":"logic","enabled":true,"attributes":null,"type":"BasicFlow",
"matches":[
{"type":"BasicFlowMatch","in_node":"node0x1","in_port":"port1@0x1"}],"path":[],
"edge_actions":{
"node0x1":[{"type":"FlowActionOutput","output":"port2@0x1"}]
}}'

curl -w "$FORMAT" http://localhost:10080/network1/flows -X POST -d '{"owner":"logic","enabled":true,"attributes":null,"type":"BasicFlow",
"matches":[
{"type":"BasicFlowMatch","in_node":"node0x1","in_port":"port2@0x1"}],"path":[],
"edge_actions":
{"node0x1":[{"type":"FlowActionOutput","output":"port1@0x1"}]
}}'
```


```bash
cd ~/odenos ; 
./odenos start -c  ~/odenos/apps/mininet_examples/single_network_control/odenos.conf
./apps/mininet_examples/single_network_control/start_mininet.py
```

```bash
curl -w "$FORMAT" http://localhost:10080/systemmanager/components/network2 -X PUT -d '{"type": "Network", "id": "network2"}'

curl -w "$FORMAT" http://localhost:10080/systemmanager/components/network1 -X PUT -d '{"type": "Network", "id": "network1"}'

curl -w "$FORMAT" http://localhost:10080/systemmanager/components/agg -X PUT -d '{"type": "Aggregator", "id": "agg"}'

curl -w "$FORMAT" http://localhost:10080/systemmanager/components/ofd -X PUT -d '{"type": "OpenFlowDriver", "id": "ofd"}'
```


```bash
curl -w "$FORMAT" http://localhost:10080/systemmanager/connections -X POST -d '{"id": "conn3", "type": "LogicAndNetwork", "connection_type":"aggregated", "logic_id": "agg", "network_id":"network2"}'

curl -w "$FORMAT" http://localhost:10080/systemmanager/connections -X POST -d '{"id": "conn2", "type": "LogicAndNetwork", "connection_type":"original", "logic_id": "agg", "network_id":"network1"}'

curl -w "$FORMAT" http://localhost:10080/systemmanager/connections -X POST -d '{"id": "conn1", "type": "LogicAndNetwork", "connection_type":"original", "logic_id": "ofd", "network_id":"network1"}'
```

```bash
echo 'curl -w "$FORMAT" http://localhost:10080/network2/flows -X POST -d '{"owner":"logic","enabled":true,"attributes":null,"type":"BasicFlow","matches":[{"type":"BasicFlowMatch","in_node":"agg","in_port":"node0x3_port3@0x3"}],"path":[],"edge_actions":{"agg":[{"type":"FlowActionOutput","output":"node0x1_port3@0x1"}]}}''

curl -w "$FORMAT" http://localhost:10080/network2/flows -X POST -d '{"owner":"logic","enabled":true,"attributes":null,"type":"BasicFlow","matches":[{"type":"BasicFlowMatch","in_node":"agg","in_port":"node0x1_port3@0x1"}],"path":[],"edge_actions":{"agg":[{"type":"FlowActionOutput","output":"node0x3_port3@0x3"}]}}'
```