Welcome to the Application_Platfrom_For_Smart_City_Like_Application wiki!
# Rules to run Communication Module
1. Download and setup docker , docker compose
2. Now goto the bootstrap module and run init.py (it is doing docker-compose up for kafka)
3. Goto the communation_module directory and import communication module
4. Call the Sample producer interface 
     import communication_module
     mess={}
     mess['K']='K'
     mess['L']='L'
     communication_module.ApplicationManager_to_ServiceLifeCycle_Producer_interface(mess)
5. Call the Sample consumer interface
   import communication_module
   def event1():
	print('Recived data from Application Manager now taking the necessary action')

   fun=event1
   communication_module.ApplicationManager_to_ServiceLifeCycle_interface(fun)
6. Videolink: https://www.youtube.com/watch?v=rixFLCBNLao&t=333s
   
