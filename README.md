# welcome-ps5
Provides instructions on how to get the "Welcome" dashboard with widgets on your jailbroken PS5.

## Prerequisites
* Jailbroken PS5 
* [offact](https://github.com/ps5-payload-dev/offact)
* [np-fake-signin](https://git.etawen.dev/earthonion/np-fake-signin)
* [ftpsrv](https://github.com/ps5-payload-dev/ftpsrv)

## Guide

1. **Fake Activation & Sign-in:** Make sure you have fake-activated your account and fake-signed in using the tools listed above.
2. **Connect via FTP:** Connect to your PS5 using an FTP client.
3. **Locate and Backup Database:** Navigate to `/system_data/priv/mms`, locate `app.db`, and **create a backup** of it in case something goes wrong.
4. **Edit the app.db file:** 
   * Open `app.db` using an SQLite editor.
   * Head over to the `tbl_iconinfo_...` table.
   * Find the entry with the titleId `NPXS40053`.
   * Locate the `visible` variable in that same index and change its value from `0` to `1`. Save the file.
5. **Upload & Apply Changes:** Re-upload the modified `app.db` file back to `/system_data/priv/mms` on your console.
6. **Home screen:** Log out and log back in on your PS5. You should now be met with the Welcome section!<img width="3840" height="2160" alt="20260815_004524_00189209" src="https://github.com/user-attachments/assets/2ccca21a-83b6-4f6b-a10b-c6339d22f665" />

