### The WPF Demo
Included is a rudimentary WPF-based demo, to show the flexibility of CryptInject in a situation where databinding is necessary. This application uses a set of random data to simulate viewing a list of medical records as entities.

The first time you open the application, there will be no data in the list. Click "Keyring Management" first. This allows you to see what keys are currently loaded.

Next, click "Generate Sample Keyring". This creates 3 keys that will be used by the sample entities: 'Sensitive Information', 'Semi-Sensitive Information', and 'Non-Sensitive Information'. These match the names given in the \[Encryptable\] attributes in the entity class. These keys are saved to the program directory as John.keyring and Jane.keyring. Jane's keyring is full-access, but John's keyring does not have the key necessary to view/change DOB and SSN.

Click "Import Partial Keyring". Select Jane's keyring and open it. Go back to the main window and click "Generate Data". This will generate our sample data and encrypt it using Jane's keyring. The data will be persisted to disk, so you can open the application in the future without having to generate the data again.

You can load and unload John and Jane's keyring to show what happens when you have different keys loaded onto the active keyring.