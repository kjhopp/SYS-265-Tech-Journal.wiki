# Configuration of FW01, WKS01, AD01, MGMT01
**IP addresses:**
Windows Server:
* ad01: 10.0.5.5
* mgmt01: 10.0.5.10
* wks01: 10.0.5.100
CentOS 7:
* web01: 10.0.5.200

# Reminder of How to Move Around Windows Server
* To change the name of the computer:
> Go to settings -- system -- about -- rename this PC
* Joining to the Domain
> Go to settings -- network settings -- change adapter options -- right-click network -- properties -- right-click IPv4 -- properties -- add to domain katie.local
*When adding wks01 -- make sure to change the preferred DNS on wks01 to 10.0.5.5

# What I want to learn more about:
* Can you have one computer on two different domains?
> You can add one computer on multiple domains, even more than 2 domains. You do this by joining the first domain as a local user and then log out from the domain and login with the local admin and join the second domain.
* What will happen when you rename your server after the AD is installed?
> When you rename your server after the AD is installed, you risk locking users out if you mess up any steps in the renaming process. You also risk that applications may be incompatible with the domain rename.
* Is Windows Server Manager the best tool or are there other tools you can use that work better?
> Other popular servers include Ubuntu Linux, Red Hat Enterprise Linux, and FreeNAS. 
*references: 
> [first question](https://serverfault.com/questions/124342/can-you-join-a-computer-to-two-domains/124345#:~:text=You%20can%20add%20the%20computer,%2D%2D%3E%20join%20the%202nd%20domain.)
> [second question](https://www.varonis.com/blog/risks-renaming-your-domain-in-active-directory/)
>


