# create Shelly Health service

Select **services** from the tabs and click **"Create Service"**

![select_service](https://user-images.githubusercontent.com/1027992/100538586-f24ec680-3230-11eb-9e70-430c8dafd9fd.png)

### add service 

Fill in the appropriate attributes:

![create_services](https://user-images.githubusercontent.com/1027992/100538713-c8e26a80-3231-11eb-897f-56953bb9be98.png)

**save to:** /shelly_service.cfg

**hostname:** select the device you previously added

**use:** generic-service, srv-perf

**check_command:** check_shelly (our previously added command)


### add check_interval attribute

Then click "**add new attribute**". From the popup select the **"check_interval"** attribute.

![check_interval](https://user-images.githubusercontent.com/1027992/100538852-7d7c8c00-3232-11eb-87cf-21ace23ecb9b.png)

Then click finish. You should see the the newly added attribute on the service configuration, add the value 1 (check is executed every minute).

![added_interval](https://user-images.githubusercontent.com/1027992/100538907-ec59e500-3232-11eb-9d88-42465afb576b.png)

Once you added the value click **apply**

### apply all changes

We now created a check_command, a host and a service. Let's apply all changes and test it..

Click apply in the tabs section:
![added_interval](https://user-images.githubusercontent.com/1027992/100538999-68ecc380-3233-11eb-849e-e21ded0fcd9c.png)

Then click** "save your changes to disk"**, then **"check your configuration changes"**.

If there's just a warning and no error everything went well.

![validate_config_changes](https://user-images.githubusercontent.com/1027992/100539061-def12a80-3233-11eb-84f5-f0145da1d54d.png)

(the above warning is no problem, it's just we haven't added contacts to be notified in case of a faulty check result).

Now click **"Reload the monitoring Core"**
