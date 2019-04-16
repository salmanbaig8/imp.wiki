#!/bin/bash
#!/usr/bin/awk -f


############################################## SCRIPT STARTS #################################################
################### FUNCTIONALITY TO CHECK MULTIPLE PROCESSES ###############################################
me=`basename "$0"`
echo "Script Name--- $me ---------"
pidCount=0

pid=$(ps -ef | grep "$me" |  grep -v grep | awk '{ print $2 }')

for i in $pid
do
      # echo "pid: $i"
        pidCount=`expr $pidCount + 1`
        if [[ $pidCount -gt 2 ]]; then
                echo -e "\n Exiting......Process $me is already running, Stop the Existing Process to Continue "
                exit
        fi

done

############################################## DECLARATIONS ##################################################
maxTries=4
connCheckCount=1
statusCount=1
time=10
# change the OMP source & backup  path example .../ObjectMigration directory
DevOmpSOURCEPATH=/u/applic/wasadmin/TRIRIGA353-US/userfiles/ObjectMigration
DevOmpBackupEPATH=$DevOmpSOURCEPATH/ompbackup_cicd
countryCode=US
FILEEXTENSION=zip
statusid=N
#Tririga Application Env
env=DEV
# Tririga DB2 Database Env
triDB=dev
RESTUrl=https://tririga.prod.us.walmart.net/tracking
#RESTUrl=https://localhost:8443/tririga-tracker/tracking
#getTririgaOmpUrl=https://localhost:8443/tririga-tracker/omPackage/$countryCode/package/$triDB
getTririgaOmpUrl=https://tririga.prod.us.walmart.net/omPackage/$countryCode/package/$triDB
#change the region/country code for region market specific implementation
#Example -  AP - JP/CN, LATAM - Latin American countries, US -US, CAN - Canada


#TODO remove omp name
#ompName=061217_PM_APAR_IV93003

#########LOG FILE ################
fileName=$(echo $me | cut -f 1 -d '.')
#echo $fileName
currDir=$(pwd)
#echo $currDir

LOGFILE=$currDir/logs/$fileName`date +%m-%d-%y`.log
###################################FUNCTION CALLS########################################################

#Function to LOG
LOG()
{
   MSG=$1
   DATETIME=`date "+%m-%d-%y:%H:%M:%S:"`
   echo "${DATETIME}:${MSG}"  >> ${LOGFILE}
}

checkForDir(){
        if [[ ! -e $1 ]]; then
            mkdir $1
        elif [[ ! -d $1 ]]; then
			echo "$1 dir already exists but is not a directory" 1>&2
        fi
}

sendMailGeneric(){
        subject=" $1 "
		body="Hi, \n\n$2 \n\nThanks \nTririga CICD Support Team "
		from=$from
		to=$TO_MAIL_IDS
		echo -e "Subject:${subject}\n${body}" | sendmail -f "${from}" -t "${to}"
}

fileCheck() {
		if [ -f $1 ]; then
            rm $1
        fi
}

ConnectivityCheck(){
	#### $1 is file name , $2 is count , $3 is API to be called ######
	if [[ ! -s $1 ]] && [[ $2 -gt $maxTries ]]; then
		echo "File $1 is empty, API: $3 call Failed"
		sendMailGeneric "API: $3 call Failed" "Please Check the Connectivity of the Server"
		exit 1
	elif [[ ! -s $1 ]]; then
		echo "Retrying ..."
		curl -X GET -k --header 'Accept: application/json' $3 >> $1
		connCheckCount=`expr $connCheckCount + 1`
	fi													
}

fileUpload(){ 
	result=$(curl -X POST -k -i -H "Content-Type: multipart/form-data" -F "file=@$1" -F "trackingModel={\"trackingId\":0,\"countryCode\":\"$2\",\"userid\":\"$3\",\"envId\":\"$4\",\"description\":\"$5\",\"zipName\":\"$6\",\"ts\":\"null\",\"moduleCode\":\"$7\",\"statusId\":\"$8\",\"omPkgId\":\"$9\"};type=application/json" $RESTUrl/$2/new) 
}

#Function for retry logic setting max number of retry
retry(){
	if [[ $1 -gt $maxTries ]]; then
		echo -e "\n #############--- Exiting ---############# \n ......Clocked maximum number of retries.... \n ......Check Logs for the Issue....."
		sendMailGeneric "Execution Stopped in $countryCode:$env" "$1"
		exit
	else
		sleep $time
	fi
}
######################################################## LOGIC ###################################################

########################CHECK FOR REQUIRED DIRECTORIES#####################
checkForDir "$DevOmpBackupEPATH"
checkForDir "logs"

## TODO change the file selection Criteria once pilot testing completed
## example - ls {*_USPM_*,*_USCM_*}.zip | grep -v *_exclude_*
#for dir in $( ls ${DevOmpSOURCEPATH}/*Test_CICD*.${FILEEXTENSION} ); do
for dir in $( ls ${DevOmpSOURCEPATH}/{*_USPM_*,*_USCM_*}.${FILEEXTENSION} ); do
	  LOG " ####################################### Script Started ###############################################"
	  echo $dir;
	  BASENAME=`basename ${dir}`
	  LOG "file base name.. ${BASENAME} "
	  ompNamewithzip=$(echo ${BASENAME})
	  LOG "omp name with zip... $ompNamewithzip "

	  ompName=$(echo "$ompNamewithzip" | cut -f 1 -d '.')
	  LOG "final omp name.. $ompName "

	  echo -e "\n ############EXTRACTING REQUIRED DATA FROM TRIRIGA DB############\n"
	  #########get the OMP description, tririga user name from Tririga DB env.
	  ##### extract OMP  attributes from JSON (OMP Description, username) and pass in to Insert webservice call
	  
	  fileCheck "pkgDesc_UserId.json"
	  curl -X GET -k --header 'Accept: application/json' $getTririgaOmpUrl/$ompName >> pkgDesc_UserId.json
	  while : ; do
		#echo "Retrying while start...."
		[[ ! -s pkgDesc_UserId.json ]] || break
		ConnectivityCheck "pkgDesc_UserId.json" "$connCheckCount" "$getTririgaOmpUrl/$ompName"
	  done
	  ## re-initialize	
	  connCheckCount=1
	  pkgDesc_UserIdResponse=$(awk 'BEGIN { FS="payload" ; print ""} {print $2} END {print ""}' pkgDesc_UserId.json)
	  
	  #echo $pkgDesc_UserIdResponse | sed 's/\"//g' | awk -v RS=',' -F: '{print $1 $2 $3}'
	  LOG "API:$getTririgaOmpUrl/$ompName Parsed Response:$pkgDesc_UserIdResponse"
	  description=$( echo $pkgDesc_UserIdResponse | sed 's/\"//g' | awk -v RS=',' -F: '$1=="description"{print $2}')
	  userId=$( echo $pkgDesc_UserIdResponse | sed 's/\"//g' | awk -v RS=',' -F: '$1=="userid"{print $2}' | sed -e 's/[{}]/''/g')
	  ompId=$( echo $pkgDesc_UserIdResponse | sed 's/\"//g' | awk -v RS=',' -F: '$2=="{id"{print $3}')
	  moduleCode=$( echo $pkgDesc_UserIdResponse | sed 's/\"//g' | awk -v RS=',' -F: '$1=="moduleName"{print $2}' | sed -e 's/[{}]/''/g')
	  
	  LOG "User:$userId OmpkgId:$ompId Desc:$description Module:$moduleCode"
	  
	  if [ $userId == null ] || [ -z $userId ]; then
		LOG " Exiting.... UserId is empty for package :"$ompName""
		sendMailGeneric "Execution Stopped in $countryCode:$env" "UserId is empty for package :"$ompName""
		exit
	  fi
		
	  rm pkgDesc_UserId.json

	  echo -e "\n################# UPLOADING PACKAGE TO NEXUS LOCATION #########################\n";

	  while : ; do
		LOG " Inside validStatusCheck :Iteration... "$statusCount"..... API being Called "$RESTUrl/$countryCode/new" ".. 
		###Function Call
		retry "$statusCount" "payload = false couldn't load the file"
		###Function Call
		LOG "parameters being passed for function fileUpload"
		LOG " $dir $countryCode $userId $env $description $BASENAME $moduleCode $statusid $ompId "
		fileUpload "$dir" "$countryCode" "$userId" "$env" "$description" "$BASENAME" "$moduleCode" "$statusid" "$ompId"
		payload=$(echo $result | sed 's/\"//g' | awk -v RS=',' -F: '$1=="payload"{print $2}')
		LOG "payload = $payload"
		[ $payload = false ] || break
		statusCount=`expr $statusCount + 1`

	  done
	  #re- initialize
	  statusCount=1
	  echo -e "\n ############### \n"
	  echo "############### RESPONSE FROM WEB SERVICE ###############"
	  echo $result

	  resstatus=$(echo $result | sed -e 's/[{}]/''/g' |  sed 's/ /,/g' | awk -v RS=',' -F: '{print $0}' | grep status | sed 's/[^0-9]*//g')

	  LOG "resstatus... $resstatus "

		if [ "$resstatus" == 200 ]; then
                echo -e "\n RECEIVED SUCCESS RESPONSE..! \n "
                mv $dir $DevOmpBackupEPATH
                echo "FILE BACKUP SUCCESSFULLY..."
				LOG "FILE BACKUP SUCCESSFULLY..."
        else
                echo "FAILURE RESPONSE...!" 
				LOG "FAILURE RESPONSE...!" 
        fi
done
LOG " ####################################### Script ENDED ###############################################"
exit
