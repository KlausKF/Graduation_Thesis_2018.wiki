#Code omitted

###################################################################################################################################################
###################################################################################################################################################
#                                       MAIN-SCRIPT
###################################################################################################################################################
###################################################################################################################################################
Function main {

    Clear-Host
    Write2Log "starting script..."
    Write2Log ""

    InitConnections

    ######################################
    # Output file creation
    if($outputFileName){
        Write2Log "Creating output file"
        CreateOutputFile -Header "variable1" + "´t" + "variable2"
    }
    ######################################
    ######################################

    Write2Log "starting CSV-Import"
    try {
        $csvCollection = ImportCsvFile -FileName $inputFileName -Delimiter ";"
    } catch {
        Write2Log "$($error[0].exception.Message) - Stopping script execution!" -Type ERROR
        exit
    }
    Write2Log "CSV-Import was successfull" -Type SUCCESS
    
    $csvLines = ($csvCollection | Measure-Object).Count
    $csvLine = 1

    foreach ($csvObject in $csvCollection) {
        Write-Progress -Activity "Processing csv lines..." -Status "$csvLine of $csvLines" -PercentComplete ($csvLine / $csvLines*100)
        Write2Log "process $csvLine of $csvLines"
        $csvLine ++
    
        if ($csvObject) {
            Write2Log ""
            Write2Log "Getting attributes from csv" -Tab 1

            # Example attribute
            $samAccountName = ($csvObject.PernrR).Trim()
            # Attributes omitted here

            try {
                Write2Log "Searching for user $samAccountName $firstname $lastname" -Tab 1
                $filter = "SamAccountName -eq '$samAccountName'"
                $adUser = Get-ADUser -Filter $filter -Server $DomainController

                if(!$adUser) {
                    Write2Log "No user found - nothing to do" -Tab 1
                       Write2Log "user $samAccountName must be craeted with script AdUserFromCsv_New.ps1" -Type ERROR -Tab 1
                                        
                } else {
                    Write2Log "User already present - changing attributes" -Tab 1 -Type HIGHLIGHT
                    $adUser = $true
                }

                if($adUser -eq $true) {
                    try {
                        Write2Log "Changing given attributes" -Tab 2
                       <# if($description) {
                            Write2Log "Setting description" -Tab 3
                            Set-ADUser -Identity $samAccountName -Description $description -Server $DomainController
                            Write2Log "Successfully set description" -Tab 3 -Type SUCCESS
                        }
                        if($upn) {
                            Write2Log "Setting UserPrincipalName" -Tab 3
                            Set-ADUser -Identity $samAccountName -userPrincipalName $upn -Server $DomainController
                            Write2Log "Successfully set UserPrincipalName" -Tab 3 -Type SUCCESS
                        }

                        if($DisplayName) {
                            Write2Log "Setting mailnickname" -Tab 3
                            Set-ADUser -Identity $samAccountName -Replace @{DisplayName = $DisplayName} -Server $DomainController
                            Write2Log "Successfully set mailnickname" -Tab 3 -Type SUCCESS
                        }
                        #>

                       #Adding other attributes ommitted

                    } catch {
                        Write2Log "Error while changing user $samAccountName `n$($error[0].exception.Message)" -Type ERROR -Tab 2
                    }
                }

            } catch {
                Write2Log $($error[0].exception.Message) -Type ERROR -Tab 1
            }

        } else {
            Write2Log "emtpy row" -Type WARNING
        }
        Write2Log ""
    }


    #region ending
    Write2Log ""
    Write2Log "--------------------------"
    Write2Log "Script finished."
    Write2Log "--------------------------"
    Write2Log ""

    if(($Global:errorCount -gt 0) -or ($Global:warningCount -gt 0)) {
        Write2Log "$Global:errorCount Errors and $Global:warningCount Warnings occured. Please check Log-File!" -Type WARNING
    } else {
        Write2Log "Script execution was successfull" -Type SUCCESS
    }