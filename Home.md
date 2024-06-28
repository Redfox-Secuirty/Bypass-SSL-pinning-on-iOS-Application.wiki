In this blog we are going to bypass SSL pinning on iOS devices, and test it on a vulnerable application aka [DVIA V2](https://github.com/prateek147/DVIA-v2).

One of the most important aspects of the whole design and development process for mobile apps has always been security. This alone has the power to create or ruin an app empire’s destiny and prosperity.  

Worryingly, the number and types of security breaches are increasing in lockstep with the number of apps available in app stores. The SSL pinning bypass is one type of breach that has grown increasingly common in the mobile arena. 

Before we get into the SSL pinning approach bypass techniques (to overcome SSL pinning on iOS devices), let’s set the stage by explaining what SSL pinning is.

# **What is SSL Pinning?**

Mobile apps commonly use SSL to safeguard transmitted data from eavesdropping and tampering while communicating with a server. SSL implementations in apps trust a server that has a certificate, which in turn is trusted by the operating system’s trust store (by default). The operating system includes a list of certificate authorities in this storage.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/c3661329-6c5b-4048-b9bb-500e8772516c)

The developer configures SSL pinning to refuse all except one or a few predetermined certificates. The application validates the server certificate with the pinned certificate whenever it connects to a server(s). The SSL connection is made if and only if the server certificate & the pinned certificate match.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/7a8323ca-cba4-417f-97ae-21d5c5d53a19)

Now that we’ve covered the basics, let’s look at the some ways to get around iOS SSL pinning, which may also serve as solutions to making your iOS apps more secure using SSL pinning.

These are some approaches that you can use to test SSL pinning.

### **Install CA Certificate** 

The first step is to install your CA. Installing your own CA on iOS is quite simple and can be done by an email attachment or a certificate download.

To begin, configure the iOS device as well as the web proxy to intercept web traffic. To access the Burp site, go to http://burp/ and choose “CA Certificate.”

Then, as seen below, an “Install” notification will appear, prompting you to execute the certificate on your iOS device.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/6a54bd4b-fe96-4f09-bddb-217494c3a46d)

You’ll get a warning that the certificate will be added to the trusted certificates list when you click the “Install” option.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/8a9c5b6c-cea5-4469-bb59-d4140fcacdcc)

After that, go to Settings > General > Profile to see if the certificate was installed.

You must manually allow trust in the installed certificate on iOS 13.3.3 and later by going to Settings > General > About > Certificate Trust Settings and then activating trust for the certificate.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/a442b58b-63f3-4108-9b49-fac35d9386ad)

If the SSL issues persist or the app crashes while waiting for a connection, the server is most likely implementing TLS chain validation or SSL certificate pinning.

## **Installing Burp Mobile Assistant**

Open Cydia on your jailbroken iOS device.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/9284b229-3f1c-40f8-a8e3-2cc3d98232b6)

Select the Sources tab from the drop-down menu. In the upper right-hand corner, tap the Edit button.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/b2e191c5-14f4-4914-b22b-756a5d4bb64e)

In the top left-hand corner, tap the Add button. Enter the following: http://[burp-host-ip]:[burp-port]. Next, add Source.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/db761736-3025-4ee9-b808-569de398d262)

To conclude, press the “Done” button.

Burp Suite should now show up as a separate source. Select Burp Suite Pro from the drop-down menu.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/96696f70-2f9e-41c6-953f-1368e36835f5)

Install Mobile Assistant from the new Cydia package source. Search for “Mobile Assistant” or explore the packages in the new source.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/7df32c28-5259-44bf-a33d-4f6f8fff1cdf)

Open the Mobile Assistant application.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/4a1d31c8-bcc4-45dd-aa4b-7f3a4ed4ccc4)

Insert the host and port details, also enable the Use Proxy.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/0927575e-a3fd-4681-8c9d-cf469d3024ea)

### **Installing SSLKillSwitch**

Search for the “SSLKillSwitch” in Cydia.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/43edffcb-c39f-4523-abb2-97c29cf84cfc)

Install the SSLKillSwitch package.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/166f4b6e-d833-4fc0-a8b3-0916e3149f3b)

Now go to Settings > SSL Kill Switch 2.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/8209ee41-8b9d-4a52-80a7-3d911ae268d6)

Enable the Disable Certificate Validation setting.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/6fc724bd-1490-4618-9c19-0b0d3217b0a8)

Begin exploring the app on your iOS device and notice how the traffic is captured by the Burp Suite.

Let’s open the DVIA V2 application and test it.

Open “Network Layer Security”:

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/b5f12df5-7c1e-4b8c-b213-20db3b1c48b1)

Now fill the required fields and “SEND OVER HTTPS”.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/4d634e10-3582-489c-8035-84b7cfdc4bc7)

As can be seen below, the request has been captured by Burp Suite Pro.

![image](https://github.com/Redfox-Secuirty/Bypass-SSL-pinning-on-iOS-Application/assets/173128884/c60ca7ad-7236-4923-abc8-73810cdf227d)

We can observe the logic behind the functions that are run when the mobile app establishes an SSL connection with the server once SSL Kill Switch loads the bypass SSL library into the application. It takes you through to the process where the iOS certificate pinning takes place. The signed application will be broken if the IPA is changed, and it will not be installed on any iOS device.

Understanding how to defeat SSL pinning in iOS is an excellent place to start when it comes to [iOS penetration testing](https://redfoxsec.com/services/mobile-application-penetration-testing/). We will be talking more about iOS app and device security in upcoming blogs.

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. With a combination of data-driven, research-based, and manual testing methodologies, we proudly deliver robust security solutions.

“[Join us](https://redfoxsec.com/contact-us/) on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/), if you want to excel in the field of cybersecurity.”