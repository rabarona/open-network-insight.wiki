This page shows how to configure Operational Analytics for DNS.

###1. Configure Global Threat Intelligence module (GTI)

**Prerequisites**

- McAfee GTI client and credentials. McAfee GTI client is not included in this project. To get a copy of their
[rest client](https://secure.mcafee.com/apps/downloads/my-products/login.aspx?region=us) and credentials (server, user,
password) get in touch with a McAfee® representative at Licensing@McAfee.com. *If you are not interested on using
McAfee GTI or you are not McAfee customer you can always disable McAfee GTI reputation check.*

- Facebook API Key. For Facebook ThreatExchange it's required to obtain first an API Key. To learn more about how to
get an API Key go to [Facebook Developers](https://developers.facebook.com/). *If you are not interested on using
Facebook ThreatExchange you can always disable ThreatExchange reputation check.*

**Configure**

 1.1. Open configuration file
		 
		[solution-user@edge-server]$ cd ~/ipython/dns/gti/
		[solution-user@edge-server]$ vi gti_config.json
 1.2. Edit *gti_config.json*

 The GTI module makes use of two third-party services, McAfee GTI and Facebook ThreatExchange.
 For each one of these services you need specific connection information.
 
 For your installation replace all the placeholders <> with the corresponding information.

    - gti: McAfee GTI service connection details.
        - server: string with McAfee GTI server.
        - user: string with McAfee GTI user.
        - password: string with McAfee GTI password.
        - ci: request body for GTI service. This string parameter is formatted as json content,
        be careful with removing scape characters for single quotes and double quotes.

        Do not remove, replace or modify the label ###QUERY###, it's a special placeholder and is required for
        reputation.py to work.
        - prn: you can give a name to your Oni instance like "CompanyX-Oni" or you can just leave as Oni.
        - refclient: absolute path for restclient. It should be the path where the *restclient* file is
        located without ending backslash i.e.

                /home/solution-user/refclient/restclient

    - fb: facebook [ThreatExchange](https://developers.facebook.com/products/threat-exchange) service connection details.
        - app_id: App id to connect to ThreatExchange service.
        - app_secret: App secret to connect to ThreatExchange service.

 1.3. Save and close *gti_config.json*

**Enable/Disable GTI service**

It's possible to disable any of the reputation services mentioned above, all it takes is to remove the configuration
for the undesired service in gti_config.json.

###2. Configure Internet Assigned Numbers Authority codes translation module (IANA)

 oni-oa solution comes with 3 csv files with different code types for DNS queries. They are usually located at
 ~/ipython/dns/iana and they can be placed in any location.

 **Configure**

 2.1. Open configuration file

		[solution-user@edge-server]$ cd ~/ipython/dns/iana/
		[solution-user@edge-server]$ vi iana_config.json
	
 2.2. Locate IANA codes files in oni-oa

 Identify the location of IANA codes files, they are usually located at
		 
		~/ipython/dns/iana
 2.3. Edit *iana_config.json*

 Replace each value with the absolute path for each IANA codes files. For example, if Iana code files are in the default
  location, your configuration file should look like this:

		{
		    "IANA": {
	             "dns_qry_class":"/home/solution-user/files/dns-qclass.csv",
	             "dns_qry_type":"/home/solution-user/files/dns-qtype.csv",
	              dns_qry_rcode":"/home/solution-user/files/dns-rcode.csv"
	          }
		 }

 2.4. Save and close *iana_config.json*

###3. Configure Network Context module (NC)

**Prerequisites**

Before start working with network context you need to generate a file with network context information. This file
should contain a list of IPs and their description in a comma separated format and should be called networkcontextDNS.csv.
This file can be placed anywhere in the system running dns_oa.py.

Example:

        IP,Description
        10.10.1.1,my.example.company.com
	    10.1.10.1,myotherexample.company.bu.com
	    10.18.132.1,onemore.company.name.com

 **Configure**
 3.1. Open configuration file
 
		[soluser@edge-server]$ cd oni-oa/ipython/dns/nc/
		[soluser@edge-server]$ vi nc_config.json

 3.2. Edit *nc_config.json*

 Once you generated a networkcontextDNS.csv file, replace the value of network_context_dns with the absolute path of
 networkcontextDNS.csv, your configuration file should look like this:
			
		{
		    NC" : {
				        "network_context_dns" : "/home/solution-user/files/networkcontextDNS.csv"
			   }
		 }
3.3. Save and close *nc_config.json*

###Next steps

Go to _Running ONI End To End_ for more information about how to execute *DNS OA*.