```mermaid
    flowchart TD
        Start((Start))-->|GET /enqInfoUpdate.do|validRequestParameters
        validRequestParameters --> getRrEnqId
        Start-->|POST /enqInfoUpdate.do|getRrEnqId

        getRrEnqId --> checkPanel{panelType\n isRakutenPanel}
        checkPanel-->|Yes|END(((End)))
        checkPanel-->|No|validateRequestParamaters
        validateRequestParamaters-->getToken
        getToken<-.->redis[Cloud-Panel-Redis]
        getToken-->removeToken
        removeToken-.->redis
        removeToken-->isValidTokenValue
        isValidTokenValue-->determineDeviceType

        determineDeviceType-->getResearchAttributes
        getResearchAttributes <-.->tb_en[(enquete )]
        getResearchAttributes-->create_isTest[Determine if research is for test or not]
        create_isTest -->getPanel_Redis

        getPanel_Redis<-.->redis1[Cloud-Panel-Redis]
        
        getPanel_Redis-->GetSurveyAnswerStatus
        
        GetSurveyAnswerStatus<-.->tb_surveyStatus[(survey_answered_status)]
        GetSurveyAnswerStatus-->checkOrderType{orderType = 1}

        checkOrderType-->|Yes|checkCloudLightSurvey[check cloudLight survey] 
        checkOrderType-->|No|getRedirectUrlConditionsByEnqId
        checkCloudLightSurvey<-.->redis2[Cloud-Panel-Redis]
        checkCloudLightSurvey --> getRedirectUrlConditionsByEnqId

        getRedirectUrlConditionsByEnqId<-.->tb_data1[(research, \n matter, \n enquete)]
        getRedirectUrlConditionsByEnqId-->getNormalUrl
                
        getNormalUrl-->|isRakutenPanel|enableToTrackRakutenSurvey
        enableToTrackRakutenSurvey-.->insertTb_asr[(ans_status_rr)]

        enableToTrackRakutenSurvey--> startAnswer
        startAnswer-->updateStartDateAndDeviceId

        updateStartDateAndDeviceId-->getEliminateResearchStartCount
        getEliminateResearchStartCount-.->tb_data2[(enquete \n Join realtime_elimination \n Join survey_answered_status)]
        
        updateStartDateAndDeviceId-.->tb_status[(survey_answered_status)]

        getEliminateResearchStartCount-->checkData{EliminateResearchStartCount > 0}     
        checkData-->|Yes|redirectTo[Redirect to EnqInfoUpdate.do]
        checkData-->|No|redirectToUrl

        redirectTo--->END
        redirectToUrl--->END

            
 ```
