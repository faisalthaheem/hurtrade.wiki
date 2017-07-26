### # Who needs access on what

trader	
1. auth exchange
1. 	own exchange
1. 	amq.gen*
1. 	own queues
	
dealer	
1. auth exchange
1. 	amq.gen*
1. 	own exchange
1. 	office exchange
1. 	office queues
1. 	own queues

Exception to above rule is if request is on auth exchange and is of type configure by a non service or admin user type then deny it.

services and admins are allowed access to everything