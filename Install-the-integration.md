## Install keymaster via HACS

While this integration can be installed manually, the recommended approach is to use the [Home Assistant Community Store](https://hacs.xyz) (HACS). If you dont't already have HACS installed, [follow the instructions here](https://hacs.xyz/docs/setup/prerequisites).

1. In the Home Assistant side menu, click **HACS**.
2. Click **Integrations**.
3. Click **Explore & Download Repositories**.
4. Search for `keymaster`.
5. Click on the matching result.
6. Click **Download**.
7. When finished installing, restart Home Assistant.

### Add keymaster integration
Next, you need to create an integration for each lock you want to control.

1. In the Home Assistant side menu, click **Settings**.
2. Click **Devices & services**.
3. Click **Add Integration**.
4. Search for `keymaster`.
5. Click on the matching result.

> ℹ️ **Note:** If the integration **_does not_** show up when searching, try refreshing the page.

The integration UI will prompt you for several values (see image below). Below we are using the default entity names that are created for a Schlage BE469 lock.

> ℹ️ **Note:** Renaming your entities is _**not required**_, but it's _recommended_ to amend the door name to the end of your entities for your sanity, example: `sensor.be469zp_connect_smart_deadbolt_user_code_backdoor`

<img src="https://github.com/FutureTense/keymaster/raw/main/docs/integration_screen_wiki.png" alt="Integration Screen" />

**1. Parent lock**

Use this to make this lock a `child` of the specified `parent` lock.  This will copy all of the names/PIN/settings from the parent to this lock.  Any changes made to the parent lock will happen on this lock allowing you to manage multiple locks from one location.

**2. Z-wave lock**

Use the dropdown and select your Z-Wave lock.  The default for Schlage looks like `lock.be469zp_connect_smart_deadbolt_locked`, this drop down will only show available lock devices.

**3. Code slots**

The number of code slots or PINS you want to manage.  The maxinum number is depedant upon your lock.  Don't create more slots than you will actually need, because too many can slow your lovelace UI down.

**4. Start from code slot #**

Unless you are using an `ID Brand` lock or a lock where the user codes do not start at slot 1, leave this as the default `1`, otherwise `ID Brand` locks start at around user code 50 due to RFID/Bluetooth/etc codes.

**5. Lock Name**

Give your lock a name that will be used in notifications, e.g. *frontdoor*

**6. Door Sensor**

If your lock has a sensor that determines if the door is opened/closed, select it here.  The Schlage doesn't have one but you can use a third party sensor or specify any sensor here.

**7. User Code Sensor**

This sensor returns the slot number for a user that just entered their lock PIN.  Schlage value: `sensor.be469zp_connect_smart_deadbolt_user_code`

**8. Access Control Sensor**

This sensor returns the command number just executed by the lock.  Schlage value: `sensor.be469zp_connect_smart_deadbolt_access_control`

**9. Path to packages directory**

The default `packages/keymaster` should suffice.
