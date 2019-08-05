1.	In the command line, type MMC and* then* click OK.
2.	In the Microsoft Management Console, on the File menu, click Add/Remove Snap-in.
3.	In the Add Remove Snap-in dialog box, click Add.
4.	In the Add Standalone Snap-in dialog box, select Certificates and then click Add.
5.	In the Certificates snap-in dialog box, select the Computer account radio button because the certificate needs to be made available to all users, and then click Next.
6.	In the Select Computer dialog box, leave the default Local computer: (the computer this console is running on) selected and then click Finish.
7.	In the Add Standalone Snap-in dialog box, click Close .
8.	In the Add/Remove Snap-in dialog box, click OK .
9.	In the left pane, expand the Certificates (Local Computer) node, and then expand the Trusted Root Certification Authorities folder.
10.	Under Trusted Root Certification Authorities, right-click the Certificates subfolder, select All Tasks, and then click Import.
11.	On the Certificate Import Wizard welcome screen, click Next.
12.	On the File to Import screen, click Browse.
13.	Browse to the location of the signed Root Certificate Authority RootCATest.cer file copied in step 1, select the file, and then click Open.
14.	On the File to Import screen, click Next.
15.	On the Certificate Store screen, accept the default choice and then click Next.
16.	On the Completing the Certificate Import Wizard screen, click Finish.
The signed root CA certificate is now installed in the Trusted Root Certification Authorities store. You can expand the Certificates subfolder under Trusted Root Certification Authorities to see the RootCATest certificate installed properly.



https://support.globalsign.com/customer/portal/articles/1226960-install-certificate---internet-information-services-iis-7
