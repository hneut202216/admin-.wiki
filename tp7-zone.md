ex 1 

$ORIGIN woodytoys.lab.
$TTL 86400 
@	IN	SOA	soa.woodytoys.lab.	hostmaster.woodytoys.lab. (
			2001062501 ; serial                     
			21600      ; refresh after 6 hours                     
			3600       ; retry after 1 hour                     
			604800     ; expire after 1 week                     
			86400 )    ; minimum TTL of 1 day  
		     
		           
	IN	NS	soa.woodytoys.lab.  
	IN      NS	resolv.woodytoys.lab.             
	
	IN	MX	10	mail.woodytoys.lab.      


	
soa	IN	A	192.168.0.2
resolv	IN	A	192.168.0.1	
dhcp	IN	A	192.168.0.3
www 	IN 	A	192.168.0.4
mail	IN	A	192.168.0.5			       


ex 2 


$ORIGIN 0.168.192.in-addr.arpa.
$TTL 86400
@   IN  SOA soa.woodytoys.lab. hostmaster.woodytoys.lab. (
            2001062501 ; serial
            21600      ; refresh after 6 hours
            3600       ; retry after 1 hour
            604800     ; expire after 1 week
            86400      ; minimum TTL of 1 day
)

    IN  NS  soa.woodytoys.lab.
    IN  NS  resolv.woodytoys.lab.

1   IN  PTR resolv.woodytoys.lab.    ; Correspondance IP à un nom de domaine
2   IN  PTR soa.woodytoys.lab. ; Correspondance IP à un nom de domaine
3   IN  PTR dhcp.woodytoys.lab.   ; Correspondance IP à un nom de domaine
4   IN  PTR www.woodytoys.lab.    ; Correspondance IP à un nom de domaine
5   IN  PTR mail.woodytoys.lab.   ; Correspondance IP à un nom de domaine

