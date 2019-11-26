Welcome to the tydom_python wiki!

# List of commands

## `GET /scenarios/file`
This will return the scenarii that are stored in the Tydom.
<br>
Syntax of response
<br>
`{"scn":[{"epAct":[{"devId":12,"epId":12,"state":[{"name":"position","value":"0"}]}],"id":15}]}`
<br>
## `PUT /scenarios/<scn_id>`
This will run the scenario referenced with `scn_id` returned in previous command


