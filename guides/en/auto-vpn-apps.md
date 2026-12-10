# Turn on the VPN for specific apps

In Shortcuts you can create an automation: when you open an app you choose, your iPhone or iPad runs a shortcut for **ВПН — и точка**.

This is handy if you only need the VPN for certain apps.

## Step 1. Create a shortcut that turns on the VPN

1. Open **Shortcuts**.
2. Tap **+**.
3. Tap **Add Action**.
4. Find **ВПН — и точка**.
5. On iOS or iPadOS 16 or later, choose **Connect VPN**.
6. Name the shortcut **Turn On VPN**.
7. Tap **Done**.

Before you create the automation, check that the shortcut runs when you start it yourself.

## Step 2. Create an automation for when an app opens

1. Open **Shortcuts**.
2. Go to the **Automation** tab.
3. Tap **+**.
4. Choose **App**.
5. Tap **Choose**.
6. Select the apps that need the VPN.
7. Keep **Is Opened** selected.
8. Tap **Next**.
9. Choose **Run Shortcut**.
10. Choose **Turn On VPN**.
11. Choose **Run Immediately**. On earlier system versions, turn off **Ask Before Running** if that switch is there.
12. Tap **Done**.

Now your device runs the VPN shortcut whenever you open one of those apps.

## Step 3. Turn off the VPN when the app closes

If you want the VPN to turn off after you leave the app, create a second automation.

1. Open **Shortcuts**.
2. Go to **Automation**.
3. Tap **+**.
4. Choose **App**.
5. Select the same apps.
6. Select **Is Closed**.
7. Tap **Next**.
8. Add the **Disconnect VPN** action of **ВПН — и точка**.
9. Choose **Run Immediately**. On earlier system versions, turn off **Ask Before Running** if that switch is there.
10. Tap **Done**.

Test both automations yourself. Running the connect shortcut again keeps an active connection as it is.

## Limitations

- The automation runs when the app opens, not before.
- The system may show a notification when the automation runs.
- Some actions may ask for confirmation if the system considers them sensitive.
- Connect VPN and Disconnect VPN need a version of the app that has these actions.

## If the VPN doesn't turn on

Check that:

1. The **Turn On VPN** shortcut works when you run it yourself.
2. The automation uses the right app.
3. The automation trigger is **Is Opened**.
4. The automation runs the right shortcut.
5. The VPN profile is already set up in **ВПН — и точка**.
6. Your device is connected to the internet.
