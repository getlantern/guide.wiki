# Security

## Recommended Security Resources
Your security needs may be different than others, depending on your location, your needs, and your particular threat model. Lantern recommends the following sources for understanding and identifying your particular security needs.

- Consumer Reports | Security Planner (https://securityplanner.consumerreports.org/)
- Miaan Digital Security Helpdesk | Assistance (https://miaan.org/projects/miaan-digital-security-helpdesk/)

## Right to be Forgotten - Account Deletion
If you would like to remove all of your personal information from our user database, please follow the following steps:

> [!WARNING]
> Account deletion is permanent. You will lose access on all devices, and any remaining Pro subscription time will be forfeited without a refund.

#### Legacy Users (version 8.3.7 or earlier)
Send and email with your request to support@lantern.io and we will manually remove your information from our system.

#### Lantern VPN Users (version 9.0.1 or later)
1. Open the main menu and navigate to the `Account` section.

<img width="585" height="1196" alt="homeScreen" src="https://github.com/user-attachments/assets/3ee84a27-78a1-4230-a692-cb791460648a" />

<img width="585" height="1196" alt="mainMenu" src="https://github.com/user-attachments/assets/18e32b00-960c-492c-84fb-cfe3f1568c15" />

2. Select `Delete Account` at the bottom of the screen, enter your Lantern Pro password, and select `Confirm Deletion`

<img width="585" height="1115" alt="DeleteAccount" src="https://github.com/user-attachments/assets/560ae420-0f3b-4415-ad27-eb7d839d5c4f" />

If you signed up with Google or Apple, select `Verify with Google` or `Verify with Apple` instead of entering a password, and use the same account you signed up with.


## Verify a File Download
How to validate that a client application file is authentic, even if downloaded through an untrusted network.

[Hash functions](https://en.wikipedia.org/wiki/Hash_function) can be used to create a unique digital signature -- a _hash_ -- for any file. Lantern captures this _hash_ when our application is compiled and publishes them on [GitHub: `lantern-binaries`](https://github.com/getlantern/lantern-binaries/). Users can run the same hash function (`SHA256`) on downloaded copies to assure they are an exact match, proving the file to be an authentic and unaltered copy of the original.

Most operating systems have built-in hash functions. Follow the steps below for your operating system to generate the hash for a file.

> [!IMPORTANT]
> Make sure to replace `C:\file\path\my_file.exe` or `/path/to/my_file` with the actual path to the file.

### MacOS or Linux
From your preferred terminal application, run the following command:
```console
openssl dgst -sha256 /path/to/my_file
```

### Windows
#### Command Prompt
1. Press `Windows`+`R` to open the Run box
2. Type `cmd` and click OK.
3. The Command Prompt window will open.
4. Run the following command:
```console
certutil -hashfile C:\file\path\my_file.exe SHA256
```

#### Power Shell
1. Press `Windows`+`R` to open the Run box
2. Type `powershell` and click OK.
3. The Windows PowerShell window will open.
4. Run the following command:
```console
Get-FileHash C:\file\path\my_file.exe -Algorithm SHA256
```
