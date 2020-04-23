Welcome to the k8s wiki!

Use presslab database hit below error when database restart

NAME                    READY   STATUS    RESTARTS   AGE                                                                                                              
mysql-client            0/1     Error     0          23h                                                                                                              
mysql-cluster-mysql-0   3/4     Running   28         6d16h                                                                                                            
mysql-cluster-mysql-1   3/4     Running   39         8d                                                                                                               
mysql-operator-0        2/2     Running   26         6d16h    

2020-04-23T00:06:57.435549Z 0 [ERROR] Error during --relay-log-recovery: Could not locate rotate event from the master.                                               
2020-04-23T00:06:57.459664Z 0 [ERROR] Slave: Failed to initialize the master info structure for channel ''; its record may still be present in 'mysql.slave_master_inf
o' table, consider deleting it.                                                                                                                                       
2020-04-23T00:06:57.459870Z 0 [ERROR] Failed to create or recover replication info repositories.                                                                      
20