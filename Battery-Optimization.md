In some cases, the phone’s operating system may stop the app from running, e.g. due to extreme battery saving or low battery. To prevent this, we recommend to ask the user to adjust the phone's battery settings. This will ensure the app runs smoothly in the background without interruption, while still consuming very little battery power. 

Notification sample: [Battery Optimization](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3419&t=9zsP6hjCFYUHEFlx-0)

### Manufacturer-specific user instruction for battery optimization in the phone's battery settings:

#### Huawei

In the next screen after clicking "Continue":

- Find QuantActions in the list of apps.
- Toggle to deactivate the system management.
- Click 'OK' to confirm.
- The app entry should show now "Managed manually".
- Done!


#### Samsung

In the next screen after clicking "Continue":

- Click on "Battery".
- Select "Unrestricted".
- Done!


#### OPPO & OnePlus

In the next screen after clicking "Continue":

- Click on "Battery usage".
- Toggle to activate both:
a) "Allow background activity"
b) "Allow auto launch"
- Done!


#### Xiaomi

In the next screen after clicking "Continue":

- First toggle to allow "Auto launch".
- Click on "Battery saving".
- In the next screen select "Unrestricted".
- Done!

---

### Why does it sometimes show high battery consumption in the phone settings?
In exceptional situations, it may happen that the battery consumption in the phone settings is temporarily displayed mistakenly higher than it actually is. The reason for this is that the operating system attributes inexplicable energy consumption, e.g., in the event of battery problems, to those apps that are running in the background.