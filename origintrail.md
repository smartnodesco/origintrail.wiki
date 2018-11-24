# Accompanying Video Tutorial @ https://www.youtube.com/playlist?list=PLlcdv7K4hW23FhWq4Jwm1fgiQlKa4AO8h

# Configure Server

1.Create the JSON Configuration File

`nano origintrail_noderc`

Format for JSON File
`{
"node_wallet": "ethereumwalletaddress",
"node_private_key": "privatekey of ethereum wallet",
"network": {
"hostname": "ipaddressofserver"
}
}`


2.Rename configuration file to .origintrail_noderc

`mv origintrail_noderc .origintrail_noderc`


3.View contents of .origintrail_noderc

`cat .origintrail_noderc`

4.Start Node on Testnet

`sudo docker run -i --name=otnode -p 8900:8900 -p 5278:5278 -p 3000:3000 -v ~/.origintrail_noderc:/ot-node/.origintrail_noderc origintrail/ot-node`

 
