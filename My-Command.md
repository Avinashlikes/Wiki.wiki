AWS

-- ssh -i /home/jenkins/.ssh/buildhost.pem centos@10.112.7.105 /home/centos/kafka_cg_adaptor_2.11-0.11.0.1/connect-run-ppe.sh 1

export AWS_DEFAULT_REGION=eu-west-1
export AWS_ACCESS_KEY_ID=AKIAI25R6MIRXQXTHPBA
export AWS_SECRET_ACCESS_KEY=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

1. Login
10.120.26.19

	0.live)  ssh -i ~/.ssh/sj03 -N -L 8609:10.116.62.110:8091 sj03@bastion.svsapi.com
	User: developer
	Password:q1w2e3r4t5

	0.ppe)  ssh -i ~/.ssh/sj03 -N -L 8666:10.120.26.19:8091 sj03@bastion.svsapi.com
	User: Administrator
	Password:passwordOSaurus5
	    
account:UKClubcard:trn:tesco:uid:uuid:22bf8400-bee0-42e6-803c-ee14d4cf8626 


	1) ssh -i ./.ssh/sj03 -N -L 1443:10.112.7.104:443 sj03@bastion.svsapi.com  -- for Jenkins box pipe-line

	2) ssh -i ./.ssh/sj03 -N -L 8511:10.112.7.104:22 sj03@bastion.svsapi.com   -- for ppe jenkins box
	[Note: create a new console and assign the buidhost key chmod 400, then run next command]
	3) ssh -i ./.ssh/buildhost centos@localhost -p 8511

	4) ssh -i ./.ssh/sj03 -N -L 8510:10.112.7.105:22 sj03@bastion.svsapi.com   -- for PPE box
	[Note: create a new console and assign the buidhost key chmod 400, then run next command]
	5) ssh -i ./.ssh/buildhost centos@localhost -p 8510

        6) ssh -i ./.ssh/sj03 -N -L 8512:10.116.63.85:22 sj03@bastion.svsapi.com  -- for PRD box
	[Note: create a new console and assign the buildhost key chmod 400, then run nex command]
	7) ssh -i ./.ssh/buildhost centos@localhost -p 8512

2.Re-Create Bastion 
	1) ansible-playbook -i inventory/localhost -e "recreate=true" build-bastion.yml --(Cumulus CICD)

[Note: For the consumers.group.id to work properly(in connect-standalone.sh or connect-distributed.sh), the combination of kafka_consumer_principals,kafka_consumer_topics and kafka_consumer_groups should be unique.These entries are there in StoredValue-Common repo in git.]

3. Code check-in in StoredValuePoint-Messaging
	
	1) clone into local - git clone <<path>>
	2) switch to branch "svp-8695-esso-file-writer" - git checkout svp-8695-esso-file-writer
	3) do the necessary changes
	4) git add -A
	   git status
           git commit- m "commit commment"
	   git status
	   git push origin svp-8695-esso-file-writer
	5) then pull-request and assign a reviewer
	6) once approved, it will get merged to master.

4. Deploy
	
	1) run the "SVS_Messages_CG_Credit_Adaptor_Deploy_PPE" pipe pile in jenkins  @AWS
	2) for standalone: 
		a) go to - kafka_cg_adaptor_2.11-0.11.0.1
		b) bin/connect-standalone.sh ./conifg/connect-standalone-ppe.properties ./config/connnect-file-sink-ppe.properties
		c) verify the file created with data in kafka_cg_adaptor_2.11-0.11.0.1/<name.txt>
	3) for distributed(optional-at least for manual run):
		a) bin/connect-distributed.sh ./config/conect-distributed-ppe.properties
		b) bin/connect-runppe.sh

5. Jenkins Scheduler Task:
	
	1) execute connect-distrubuted.sh ./config/connect-distributed-ppe.properties
	2) execute connect-run-ppe.sh 5 -[for 5 min]
	3) stop kafka distributed worker process
	4) <<SCP>> the cg output files from centos->Jenkins->sfg
        5)Delete from ppe and jenkins


6. Find log:
	
	1) general logs -  go to /tmp/cg-adaptor then tail -f app.log
	2) business validation log: /tmp/cg-adaptor-business-validation-errors -- then tail -f app.log
	3) how to go to kafa files in PPE centos server:
		a) go to- kafka_cg_adaptor_2.11-0.11.0.1 - from home
7. IntellijIdea

	1) 	VS -IDEA
		F10 - F8
		F11 - F7
		F5 - F9
		F12 - ctrl+b
		ctrk+space - alt+<enter>

8: Move a file from local to server 

	1. send file to bastiion box
		scp -i ./.ssh/sj03 /Users/avinashthakur/Documents/Work/Tesco/StoredValuePoints-Messaging/svp-kafka-connect-credited-events-file-writer/build/libs/cg-credit-adaptor-connector-1.0.0.jar sj03@bastion.svsapi.com:/home/sj03

		scp -i ./.ssh/sj03 /Users/avinashthakur/Documents/Work/Tesco/StoredValuePoints-Messaging/svp-kafka-connect-credited-events-file-writer/build/libs/cg-credit-adaptor-converter-1.0.0.jar sj03@bastion.svsapi.com:/home/sj03

	2. Send from bastion box to ppe box 
		scp -i /home/sj03/buildhost /home/sj03/cg-credit-adaptor-connector-1.0.0.jar centos@10.112.7.105:/home/centos/

	3. Send to live :
		scp -i /home/sj03/buildhost /home/sj03/connect-auth-dummy-branch.properties centos@10.116.63.85:/home/centos/

	3. Connect to bastion box
		
		ssh -i ./.ssh/sj03 sj03@bastion.svsapi.com

	
	4. Live to bastion
		scp -i /home/sj03/buildhost  centos@10.116.63.85:/home/centos/ /home/sj03/

                scp -i ./.ssh/sj03  centos@10.116.63.85:/home/centos/ /home/sj03/
	
9. Basic template:

	scp -i /home/jenkins/.ssh/buildhost.pem centos@10.112.7.105:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/cg-customer-credit-points.txt /var/sftp/sfg_downloads/ngc_ukcc_balance_xfr_user/nonprod
        ssh -i /home/jenkins/.ssh/buildhost.pem centos@10.112.7.105 mv /home/centos/kafka_cg_adaptor_2.11-0.11.0.1/cg-customer-credit-points.txt /home/centos/kafka_cg_adaptor_2.11-0.11.0.1/processed/cg-customer-credit-points-$(date -d "today" +"%Y%m%d%H%M").txt

10. SSHPass was not working
	
	https://stackoverflow.com/questions/3663895/ssh-the-authenticity-of-host-hostname-cant-be-established


11. Docker --
	
	1) find all the container runing in docker 
	   docker ps

	2) go to any container running 
	   docker exec -it container-name bash

	3)



12. Steps to build jar files

         ./gradlew :svs-kafka-connect:clean :svp-kafka-connect-credited-events-file-writer:kafkaConnectorJar :svp-kafka-connect-credited-events-file-writer:kafkaConverterJar

	cd svp-kafka-connect-credited-events-file-writer/build/libs

	#Deploy jars
	scp -i /home/ec2-user/.ssh/buildhost.pem cg-credit-adaptor-connector-1.0.0.jar  centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/libs
	scp -i /home/ec2-user/.ssh/buildhost.pem cg-credit-adaptor-converter-1.0.0.jar  centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/libs


	#Deploy properties files
	cd ../
	cd resources/main


	scp -i /home/ec2-user/.ssh/buildhost.pem connect-distributed.properties centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/config
	scp -i /home/ec2-user/.ssh/buildhost.pem connect-file-sink.properties centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/config
	scp -i /home/ec2-user/.ssh/buildhost.pem connect-file-sink-properties.json centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/config
	scp -i /home/ec2-user/.ssh/buildhost.pem connect-run.sh centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1
	scp -i /home/ec2-user/.ssh/buildhost.pem connect-standalone.properties centos@10.116.63.85:/home/centos/kafka_cg_adaptor_2.11-0.11.0.1/config

13. printf "T%09d" $(expr `cat cg-customer-credit-points.txt | wc -l` - 1)>>cg-customer-credit-points.txt
14. 

15. Update git password:
		git config --global credential.helper osxkeychain.  — for mac
		git config --global credential.helper wincerd.  — for window


16.  cp -avr /home/avinash/letters /usb/backup
 

grep -aRi jeff *



17.  tar -cvzf may_arch.tar.gz my_folder.     —> create from my folder a zip file
          tar -xvzf may_arch.tar.gz.                      —> extract from zip to unzip 

 18. Git remove untracked files:
	git clean -fd —dry-run
         Then clean if clear
	git clean -fd
19. Git onstage
	git reset —filename



Command+ option + H + M ===> minimize all


13. printf "T%09d" $(expr `cat cg-customer-credit-points-201907131615.txt | wc -l` - 1)>>cg-customer-credit-points-201907131615_count.txt
