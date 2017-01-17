#Production Server Access:<br>
Access to Production Servers is controlled with AWS accounts. If you do not
have an account please contact Kevin Graves.<br>

#Troubleshooting:<br>
Check wirehub for new articles:<br>
https://wirehub-digitalfirstmedia-com.go-vip.co/wp-admin
<br>
If recent articles in past 2 hours have not gone into wirehub check UI:

Check StormFront UI:<br>
http://ec2-52-32-255-112.us-west-2.compute.amazonaws.com:8080/index.html
<br>
Click PubSubHubTopology link. If things look really dead click Kill button.<br>


ssh -i .ssh/dfm/stormfrontprod.pem    ubuntu@ec2-52-32-255-112.us-west-2.compute.amazonaws.com<br>
tail -f /home/storm/apache-storm/logs/*.log<br>

sudo stop storm-nimbus<br>
sudo stop storm-supervisor<br> 
sudo stop storm-ui<br>
sudo stop storm-logviewer<br>
sudo start storm-nimbus<br>
sudo start storm-supervisor<br> 
sudo start storm-ui<br>
sudo start storm-logviewer<br>

#Deploy:<br>
Deactivate, wait, and deploy.

If stopping and starting services (steps above) does not fix wirehub getting new articles,
we need to Deploy Storm.<br>
https://digital-first-media.deploybot.com/session/new
<br>

#DEV:<br>
StormFront/PubSubHub-dev<br>
ubuntu@ec2-54-209-87-212.compute-1.amazonaws.com<br>
StormFront/Interface-dev<br>
ubuntu@ec2-52-90-252-213.compute-1.amazonaws.com<br>

Dev StormUI: http://ec2-54-209-87-212.compute-1.amazonaws.com:8080/<br>


#PROD:<br>
StormFront/PubSubHub-master<br>
ubuntu@ec2-52-32-255-112.us-west-2.compute.amazonaws.com<br>
StormFront/Interface-master<br>
ubuntu@ec2-52-33-150-99.us-west-2.compute.amazonaws.com<br>
StormFront/Redis-master<br>
ubuntu@ec2-52-35-19-0.us-west-2.compute.amazonaws.com<br>
StormFront/Redis-slave<br>
ubuntu@ec2-52-33-201-116.us-west-2.compute.amazonaws.com<br>

Prod StormUI: http://ec2-52-32-255-112.us-west-2.compute.amazonaws.com:8080/<br>
Prod Glassfish Interface:<br>
https://ec2-52-33-150-99.us-west-2.compute.amazonaws.com:7727<br>