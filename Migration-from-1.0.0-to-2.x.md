## Migrate from 1.0.0 to 2.x

If you're installing a fresh version of this integration, you can skip this page, as everything will function correctly right out of the box. 

However, if you're **upgrading from version 1.0.0** to version `2.x`, please follow these steps to ensure a seamless upgrade.

### Uninstall the Previous Integration and Install 2.0.0

- Navigate to Home Assistant and go to `Settings > Device & Services`.
- Locate and select the "Elmo/IESS Alarm" integration.
  
  <img width="400" alt="image" src="https://github.com/palazzem/ha-econnect-alarm/assets/1560405/f6b50e09-231a-47d2-ae70-4587b7e3a426">
  
- Click on the three dots, then choose "Delete" to remove the integration.

  <img width="400" alt="image" src="https://github.com/palazzem/ha-econnect-alarm/assets/1560405/62b29202-bb69-49ff-a7a4-c85541d10e8b">

- If installed manually (not via HACS), delete the folder named `custom_components/elmo_iess_alarm` in your HA configuration folder.
- Install the updated integration in `custom_components/econnect_metronet`.
- Restart Home Assistant.
- Go back to `Settings > Device & Services` in Home Assistant and opt for "Add Integration".
- Search and select "e-Connect/Metronet Alarm", then continue with its installation.

  <img width="400" alt="image" src="https://github.com/palazzem/ha-econnect-alarm/assets/1560405/5832ec1d-8723-4133-9035-39c7d6ea8ac7">

### Dashboard Updates

Upon migrating to the newer version, you might notice that your previous dashboards reference an outdated entity ID:

  <img width="400" alt="image" src="https://github.com/palazzem/ha-econnect-alarm/assets/1560405/b455f0ef-2623-42e6-b7aa-3c8e170d0a52">

To finalize the migration, update all dashboards. You can find all sensors and sectors as `binary_sensor.econnect_metronet_*`.