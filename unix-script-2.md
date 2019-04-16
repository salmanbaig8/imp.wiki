#!/bin/bash
#!/usr/bin/awk -f

# @Author:Salman Baig - vn501wo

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
#change the region/country code for region market specific implementation
#Example -  AP - JP/CN, LATAM - Latin American countries, US -US, CAN - Canada
rc=US
# change Env base on target server when OMP need to be imported and this script hosted
## example - TEST, MC!, DR
env=TEST
loadingStat=L
readyStatus=R
errorStatus=E
time=20
retryTime=5
count=1
statusCount=1
getOmpCount=1
connCheckCount=1
maxTries=20
numZero=0
#baseUrl=https://localhost:8443/tririga-tracker/tracking
baseUrl=https://tririga.prod.us.walmart.net/tracking
trackerUrl=$baseUrl/$rc/$env/$loadingStat
trackerErrorStatUrl=$baseUrl/$rc/$env/$errorStatus

#Variables Initialization
updateRecStatus=""
updateRecStat=""
message=""

## TODO change to actual nexus url specific to Country/Region
nexusUrl=http://repo.wal-mart.com/content/repositories/snapshots/TririgaOMP/TEST/$rc
## TODO change the path to actual import directory
importDir=/u/applic/wasadmin/TRIRIGA353-US/userfiles/ObjectMigration/UploadsWithImport
fileExtension=zip

# Email Configuration
from=TRIRIGA_CICI_Support@walmart.com
TO_MAIL_IDS=salman.baig@walmart.com
#,pranay.samarth@walmart.com

# Tririga Related Env Details
triDB=TEST
#ompName=20180710_CM_JP_Defect_6144_6218_Fix
#TODO URL change
#tririgaBaseUrl=https://10.226.196.88:8443/tririga-tracker/omPackage
tririgaBaseUrl=https://tririga.prod.us.walmart.net/omPackage/$rc
tririgaStatusUrl=$tririgaBaseUrl/status/$triDB

#OMP Status List for OMP deployment Failure cases
importFailed=6
importPending=5
validationPending=7
imported=3
validationFailed=8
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

#Function to get Zip/Package name for the related Tracking ID
getPackageName(){
                for i in "${!id_zipMap[@]}"
                        do
                        if [[ $i -eq $1 ]]; then
                        #echo "key  : $i"
                        #echo "value: ${id_zipMap[$i]}"
                        zipname=${id_zipMap[$i]}
                        #echo $zipname
                        fi
                done;
                echo $zipname
}

#Function to get UserName for the related Tracking ID
getUserName(){
                for i in "${!id_userIdMap[@]}"
                                do
                                        if [[ $i -eq $1 ]]; then
                                        #echo "key  : $i"
                                        #echo "value: ${id_userIdMap[$i]}"
                                        uploader=${id_userIdMap[$i]}
                                        fi
                done;
                echo $uploader
}

                ## Function to check for payload for the OMP
                                checkForOmpPayload()
                                {
                                sleep $time
                                ##Webservice Call to get the latest OMP status and get the status from Json response
								fileCheck "tririgaStatus.json"
                                curl -X GET -k --header 'Accept: application/json' $tririgaStatusUrl/$1 >> tririgaStatus.json
									while : ; do
										#echo "Retrying while start.... If file is empty: Scenario:'curl: couldn't to host error message' method is recalled again"
										[[ ! -s tririgaStatus.json ]] || break
										ConnectivityCheck "tririgaStatus.json" "$connCheckCount" "$tririgaStatusUrl/$1"
									done

                                tririgaStatus=$(cat tririgaStatus.json | sed -e 's/[{}]/''/g' | sed s/\"//g | awk -v RS=',' -F: '$1=="payload"{print $2}')

                                if [ $tririgaStatus == null ]; then
                                        rm tririgaStatus.json
										payloadFailedMessage="PAYLOAD IS EMPTY/NULL,COULDN'T GET ANY DATA FOR THE PACKAGE"
                                        LOG "..TrackingID:"$2 $payloadFailedMessage" "$packageName".."
                                        updateRecordStatus "$2" "$errorStatus"
										echo -e "\nExiting................"
                                        sendMail "$2" "$initialPackageName" "$uploadedBy" "$payloadFailedMessage"
                                        exit 1
                                fi
                                }

                                ## Function to get the latest OMP status
                                getOmpStatus(){
										fileCheck "tririgaStatus.json"
                                        ##Webservice Call to get the latest OMP status and get the status from Json response
                                        curl -X GET -k --header 'Accept: application/json' $tririgaStatusUrl/$1 >> tririgaStatus.json
										while : ; do
											#echo "Retrying while start...."
											[[ ! -s tririgaStatus.json ]] || break
											ConnectivityCheck "tririgaStatus.json" "$connCheckCount" "$tririgaStatusUrl/$1"
										done

                                        tririgaStatusResponse=$(awk 'BEGIN { FS="payload" ; print ""} {print $2} END {print ""}'  tririgaStatus.json )
                                        packageStatus=$( echo $tririgaStatusResponse | sed 's/\"//g' | awk -v RS=',' -F: '$1=="status"{print $2}')
                                        echo $packageStatus

                                rm tririgaStatus.json
                                }

                                #Function to Update Record Status
                                updateRecordStatus() {
                                        user=$(getUserName "$1")
										#echo -e "\n UPDATING RECORD STATUS \n"
                                        LOG "Inside updateRecordStatus: update URL... "$baseUrl/$rc"/update/"$line/$env"/"$2/$user".."
                                        #echo -e "update URL... "$baseUrl/$rc"/update/TRACKING ID/ENV ID/Status/User..\n"
                                        updateUrl=$baseUrl/$rc/update/$1/$env/$2/$user
                                        #Checking for Database Timeout while updating Record Status and Retry
                                        validStatusCheck  "$updateUrl"
                                }

                                updateDepSeq(){
                                #echo "Enter updateDepSeq"
                                #echo $1
                                if [ "$1" -eq 200 ]; then
                                echo -e "\n ############# UPDATE SUCESSFUL ############# \n ############# UPDATING DEPLOYMENT SEQUENCE #############\n"
                                updateDeploymentSeqStatus "$2"
                                fi
                                }















                                #Function to Update Deployment Sequence Status
                                updateDeploymentSeqStatus() {
                                        user=$(getUserName "$1")

                                        LOG "updateDepSeq URL... "$baseUrl/$rc"/update/"$line/$1"/"$numZero/$user".. Sending Zero to update Tracking ID as Deployment Seq"
                                        #echo -e "updateDepSeqUrl URL... "$baseUrl/$rc"/updateDeploymentSequence/TRACKING ID/Zero/User..\n"
                                        updateDepSeqUrl=$baseUrl/$rc/updateDeploymentSequence/$1/$numZero/$user
                                        #Checking for Database Timeout while updating Record Status and Retry
                                        validStatusCheck  "$updateDepSeqUrl"
                                }

                                #Function to Extract status response of any Request
                                restCall() {
										LOG "Inside Method restCall: API: $1"
                                        response=$(curl -X GET -k --header 'Accept: application/json' $1)
										while : ; do
                                            LOG "Inside Method restCall: response=$response"
											retry "$connCheckCount" "Empty Response"
											#####Logic for connectivity failure ############
											[[ -z "$response" ]] || break
											validStatusCheck "$1"
											connCheckCount=`expr $connCheckCount + 1`
										done
                                        resstatus=$(echo $response | sed -e 's/[{}]/''/g' |  sed 's/ /,/g' | awk -v RS=',' -F: '{print $0}' | grep status | sed 's/[^0-9]*//g')

										#re- initialize
										connCheckCount=1
										LOG "Method restCall Result: $resstatus"
										echo $resstatus
                                }

                                #Function to verify and retry the update request in case of Db connection Exception
                                validStatusCheck() {
                                        while : ; do
                                                LOG " Inside validStatusCheck :Iteration... "$statusCount"..... API being Called "$1".. "
                                                ###Function Call
												if [[ ! -z $responseStatus ]]; then
												LOG "responseStatus=$responseStatus Method=validStatusCheck"
												fi
                                                retry "$statusCount" "responseStatus==500"

                                                ###Function Call
                                                responseStatus=$(restCall "$1" "$statusCount" )
                                                [[ "$responseStatus" == 500 ]] || break
                                                statusCount=`expr $statusCount + 1`

                                        done
										#re- initialize
                                        statusCount=1
                                        echo $responseStatus
                                }

                                #Function for retry logic setting max number of retry
                                retry(){
										LOG " Inside retry method CountValue: "$1" "
                                        if [[ $1 -gt $maxTries ]]; then
                                                echo -e "\n #############--- Exiting ---############# \n ......Clocked maximum number of retries.... \n ......Check Logs for the Issue....."
												LOG "Hit Max number of Retries:$1 Issue:$2"
												sendMailGeneric "Execution Stopped in $rc:$env" "Failure Error Message:$2"
                                                exit
                                        else
												LOG "Sleeping for $retryTime to wait for Webservice call completion"
                                                sleep $retryTime
                                        fi
                                }

                                #Function to Send Mail
                                sendMail(){
                                        subject="CRITICAL - OMP PACKAGE in $rc:$env "$4" "
                                        body="Hi, \n\nPlease check package deployment Error ASAP...\n\nPlease find related details: \nTrackingID="$1" \nPackageName="$2" \nUploadedBy="$3" \n\nThanks \nTririga CICD Support Team "
                                        from=$from
                                        to=$TO_MAIL_IDS
                                        echo -e "Subject:${subject}\n${body}" | sendmail -f "${from}" -t "${to}"
                                }

								sendMailGeneric(){
                                        subject=" $1 "
                                        body="Hi, \n\n$2 \n\nThanks \nTririga CICD Support Team "


                                        from=$from
                                        to=$TO_MAIL_IDS
                                        echo -e "Subject:${subject}\n${body}" | sendmail -f "${from}" -t "${to}"
                                }

                                checkForDir(){
                                        if [[ ! -e $1 ]]; then
                                                mkdir $1
                                        elif [[ ! -d $1 ]]; then
                                                LOG "$1 dir already exists but is not a directory" 1>&2
                                        fi
                                }
								
								ConnectivityCheck(){
										LOG "Inside method ConnectivityCheck, parameters being passed $1 $2 $3"
										#### $1 is file name , $2 is count , $3 is API to be called ######
										if [[ ! -s $1 ]] && [[ $2 -gt $maxTries ]]; then
											echo "File $1 is empty, API: $3 call Failed"
											sendMailGeneric "API: $3 call Failed in $rc:$env" "Please Check the Connectivity of the Server"
											exit 1

										elif [[ ! -s $1 ]]; then
											echo "Retrying ..."
											curl -X GET -k --header 'Accept: application/json' $3 >> $1
											connCheckCount=`expr $connCheckCount + 1`
										fi

								}
								
								fileCheck() {
								#See if temp file exists before storing response value
									if [ -f $1 ]; then
                                    rm $1

									fi
								}
								
								integerCheck(){
								#To check whether the output is an integer value
									if [[ "$1" =~ ^-?[0-9]+$ ]]; then
										LOG "Value is Integer: $1"
									else
										LOG "Value is not an Integer: $1, Failed Method:$2"
										echo -e "\n Failed due to Value check"
										sendMailGeneric "Critical Script Stopped Executing in $rc:$env" "Expected value was not Integer, Check Logs"
										exit 1
									fi
								}
								
								curlDownloadRetry(){
										LOG "Inside Method curlDownloadRetry Trying to download $1"
                                        while true; do
                                                retry "$connCheckCount"
                                                curl --fail -O "$1" && break ||
                                                LOG "Download failed for url: $1"
                                                echo -e "\nDownload failed retrying...\n"
                                                connCheckCount=`expr $connCheckCount + 1`
                                        done
                                        #re- initialize
                                        connCheckCount=1
                                }
######################################################## LOGIC ###################################################
#re- initialize is done to keep check the count of max retries in case of multiple file triggers

########################CHECK FOR REQUIRED DIRECTORIES#####################
checkForDir "$importDir"
checkForDir "logs"

echo -e "\n############# SCRIPT STARTS CHECKING FOR ERROR PACKAGES ###############\n"
LOG "##################SCRIPT STARTS SCANNING FOR ERROR PACKAGES##################################"
fileCheck "tmpE.json"
curl -X GET -k --header 'Accept: application/json' $trackerErrorStatUrl >> tmpE.json
	while : ; do
	#echo "Retrying while start...."
		[[ ! -s tmpE.json ]] || break
		ConnectivityCheck "tmpE.json" "$connCheckCount" "$trackerErrorStatUrl"
	done
## re-initialize	
connCheckCount=1
#extract tracking id, user and zip name
errorPackageDetails=$(awk -F '[][]' '{print $2}' tmpE.json|awk '{gsub("}," , "\n")} 1'|sed -e s'/{//g' -e 's/}//g'|awk -F "," '{print $1,$4,$6}')
outpackageDetails=$(echo $errorPackageDetails)
errorTrackingId=$(echo $errorPackageDetails | sed 's/\"//g' | awk -v RS=" " -F: '$1=="trackingId"{print $2}')
errorZipName=$(echo $errorPackageDetails | sed 's/\"//g' | awk -v RS=" " -F: '$1=="zipName"{print $2}')
errorUserid=$(echo $errorPackageDetails | sed 's/\"//g' | awk -v RS=" " -F: '$1=="userid"{print $2}')
rm tmpE.json

if [[ -z "$outpackageDetails" ]]; then
echo -e "\n ################ NONE FOUND ######################"
LOG "NO PACKAGES WITH ERROR FOUND"
break
else
        errorMessage="Please Deploy the Error Package ASAP For the Package Deployment Process to Continue"
        LOG "$errorMessage"
        sendMail "$errorTrackingId" "$errorZipName" "$errorUserid" "$errorMessage"
        exit
fi

echo -e "\n############# GETTING LOADED PACKAGES ###############\n"
fileCheck "tmp.json"
curl -X GET -k --header 'Accept: application/json' $trackerUrl >> tmp.json
	while : ; do
	#echo "Retrying while start...."
		[[ ! -s tmp.json ]] || break
		ConnectivityCheck "tmp.json" "$connCheckCount" "$trackerUrl"
	done

tracking=$(awk 'BEGIN { FS="[" ; print "###"} {print $2} END {print "##"}' tmp.json | grep trackingId)

rm tmp.json
connCheckCount=1
#echo $tracking

if [[ -z "$tracking" ]]; then
 echo -e "\n....EXITING NO DATA TO PROCESSED ........"
 echo "....................BYE............................."
 LOG "No data to process with Status L"
 exit
fi

echo -e "\n ############# Fetching Tracking ID's #############"
fileCheck "tmp1.json"
echo $tracking >> tmp1.json

#extract tracking id, user and zip name
trackerDetails=$(awk -F '[][]' '{print $1}' tmp1.json |awk '{gsub("}," , "\n")} 1' | sed -e s'/{//g' -e 's/}//g' | awk -F "," '{print $1,$3,$4,$6}')

rm tmp1.json

#echo $trackerDetails

# creating associative array of tracking ID and zip Name
        declare -A id_zipMap

        while read -r line; do
        #echo $line
        trackingId=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="trackingId"{print $2}')
        zipName=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="zipName"{print $2}')

        id_zipMap[$trackingId]=$zipName

        done <<< "$trackerDetails"

# creating associative array of tracking ID and UserId

        declare -A id_userIdMap

        while read -r line; do
        #echo $line
        trackingId=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="trackingId"{print $2}')
        userId=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="userid"{print $2}')

        id_userIdMap[$trackingId]=$userId

        done <<< "$trackerDetails"

        # creating associative array of tracking ID and zip Name
        declare -A id_StatusMap

        while read -r line; do
        #echo $line
        trackingId=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="trackingId"{print $2}')
        statusId=$(echo $line | sed 's/\"//g' | awk -v RS=" " -F: '$1=="statusId"{print $2}')

        id_StatusMap[$trackingId]=$statusId

        done <<< "$trackerDetails"


result=$(echo $tracking | sed -e 's/{}/''/g' | awk -v RS=',' -F: '{print $1 $2}' | grep trackingId | sed 's/[^0-9]*//g')

echo -e "\nList of Tracking ID's..."$result
LOG "List of Tracking ID's...$result"
# Loop through each tracking id ready for deployment
        while read -r line; do
                                pkgName=$(getPackageName "$line")
                                initialPackageName=$(echo "$pkgName" | cut -f 1 -d '.')
                                uploadedBy=$(getUserName "$line" )
                                LOG "Tracking id :"$line"... Downloading related Package..."$initialPackageName".."
                                echo -e "\n... Downloading related Package..."

                        #append OMP name while dropping the .zip file, example OMP name imported should display as tracking id-OMP name
                                cd $importDir && { curlDownloadRetry "$nexusUrl/$line.$fileExtension" ;
                                mv $line.$fileExtension $line-$initialPackageName.$fileExtension ;
                                cd -; }
                                packageName=$line-$initialPackageName

                                echo -e "\n ########Checking for Payload $packageName####### \n "
                                checkForOmpPayload "$packageName" "$line"
								#re- initialize
								connCheckCount=1

                                LOG " ########Getting Package Deployed Status $packageName####### "
                                echo -e "\n  ########Getting Package Deployed Status #########"

                                ompStatus=$(getOmpStatus "$packageName")
								LOG "OMPStatus = $ompStatus"
								integerCheck "$ompStatus" "getOmpStatus"

                                LOG "...Current Package Status : "$ompStatus" "

                                while [[ -z "$ompStatus" ]]; do
									  LOG "OMPStatus = $ompStatus"
                                      retry "$getOmpCount" "couldn't retrieve the proper OMP status"
                                      echo -e "\nRetrying.... \n "
                                      ompStatus=$(getOmpStatus "$packageName")
                                      LOG "...Current Package Status : "$ompStatus" "
                                      getOmpCount=`expr $getOmpCount + 1`
                                done
								#re- initialize
								connCheckCount=1

                                if [[ "$ompStatus" -eq "$imported" ]]; then
                                        # set the status to deployed (R), meaning ready for Next Env deployment
                                        echo -e "\nImport sucessful... updating status....\n"
                                        LOG "Import sucessful... updating status $line $readyStatus"
                                        updateRecStatus=$(updateRecordStatus "$line" "$readyStatus")

                                        LOG "updateRecStatus: $updateRecStatus"
                                        updateRecStat=$(echo $updateRecStatus)


                                        #function call for Deployment Seq update
                                        updateDepSeq "$updateRecStat" "$line"







                                else
                                    while [[ $ompStatus != $imported ]] ; do

                                         if [ "$ompStatus" -eq "$importPending" ] || [ "$ompStatus" -eq "$validationPending" ] ; then
                                            LOG "#####Waiting For Package to be Imported - Iteration: "$count" - Completed..For TrackingID : "$line" ..####\n"
                                            count=`expr $count + 1`
											LOG "OMPStatus = $ompStatus"
                                            retry "$count" "couldn't retrieve the proper OMP status"
                                            ompStatus=$(getOmpStatus "$packageName")
                                            LOG "\n...Current Package Status : "$ompStatus" "

                                       elif [ "$ompStatus" -eq "$importFailed" ] || [ "$ompStatus" -eq "$validationFailed" ]; then

                                       ## Update the OMP tracker status to Error (E), not to pull the same OMP in next cycle
                                       ## Send Email aborting the process in case of failure get most of the details like OMP id, Tracking id, OMP name, Env, user id
                                            updateRecordStatus "$line" "$errorStatus"
                                            LOG "sending email..."
                                            if [ "$ompStatus" -eq "$importFailed" ] ; then
                                               message=PACKAGE_IMPORT_FAILED
                                          elif [ "$ompStatus" -eq "$validationFailed" ]; then
                                               message=PACKAGE_VALIDATION_FAILED
                                            fi

                                            #Function call to Send Mail
                                            sendMail "$line" "$packageName" "$uploadedBy" "$message"
                                            LOG "process exiting due to "$message".."
                                            echo "process exiting"
                                            exit
                                         fi
                                    done

                                    # set the status to deployed (R), meaning ready for Next Env deployment
                                    LOG "Import sucessful... updating status...."
                                    updateRecStatus=$(updateRecordStatus "$line" "$readyStatus")
                                    updateRecStat=$(echo $updateRecStatus)



                                    #function call for Deployment Seq update
                                    updateDepSeq "$updateRecStat" "$line"




                                    count=1
                                fi

        done <<< "$result"
		sendMailGeneric "Execution Completed,Please Check the Imported Packages in $rc:$env" "All the Successful Packages have been downloaded to $rc:$env..." 
        echo "#################################Process Completed ########################"
        LOG "#################################Process Completed ########################"
exit
