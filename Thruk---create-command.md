
# Create monitoring command

At first we need to login to Thruk, the default WebUI from omd-labs edition..

The login is https:// + ip address + / + sitename, in my example

`https://192.168.178.253/monitoring/`

Login is **omdadmin** and the passwort from the site (remember?)

![omd_4](https://user-images.githubusercontent.com/1027992/100497680-65870880-315d-11eb-8911-b65259582e4c.png)

On the left menu select "config tool"

![omd_5](https://user-images.githubusercontent.com/1027992/100497921-daa70d80-315e-11eb-9c1a-6e3b8727f7a8.png)

Then choose the command tab and clich "create new command" on the right panel

![choose_command](https://user-images.githubusercontent.com/1027992/100497922-e09cee80-315e-11eb-8f19-530c098b38fe.png)

Now we specify the command parameters..

![create_command](https://user-images.githubusercontent.com/1027992/100497925-e692cf80-315e-11eb-9238-7d2a10756105.png)

save_to: `/command_shelly.cfg`

command_name: `check_shelly`

command_line: `$USER2$/check_shelly -h=$HOSTADDRESS$`

**Note:** In this example Shellys have no username & password set.

Then click **apply** and proceed with the next step adding your first host.
