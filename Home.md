Welcome to the appleVPPDocs wiki!

## Apple VPP Token test 

1. Download and install Insomnia app
  * https://insomnia.rest/download/
![insomnia download](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-01-01-insomniadownload.png)

2. Launch Insomnia app

3. Click add a New Request
![new request](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-02-01-NewRequest-insomnia.png)

4. Put new request name
  * Name : apple VPP Token Test
![New Reuqest window](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-02-02-NetRequest-insomnia.png)

5. Created a new request
![created new request](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-02-03-CreatedNewRequest-insomnia.png)

6. Put Testing URL
  * https://vpp.itunes.apple.com/WebObjects/MZFinance.woa/wa/getVPPAssetsSrv
![Put URL](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-03-01-URLInput-Insomnia.png)

7. Put Header value
  * Key : Content-Type
  * Value : application/JSON
![header](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-03-02-Header-Insomnia.png)

8. Put Body
  * Body type : JSON
  * Value : {"sToken":"<Your VPP Token>"}
![vpp token sample](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-03-04-JSONBody-Insomnia.png)

9. Check Result
![vpp test result](https://github.com/LowyShin/appleVPPDocs/blob/master/images/VPPTest/VPPTest-ss-03-05-Result-Insomnia.png)
