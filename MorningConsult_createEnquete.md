# Create enquete (MO's enquete = MC's quota) for MC Overview

- The diagram below corresponds to the flow for JointDSyncNetDevShell.php file (to be created)

# Overall Design

```mermaid
flowchart TB
    Start((Start))-->|params: companyId|A("1. Get all tasks (task_status < 90) by companyId from MC \n $this->JointDTask->getQueueTasks();")
    A<-.->tb0[(joint_d_tasks)] 
    A -->foreach1
        subgraph foreach1["2. process each $task"]
            direction TB
            B["3. Get JointDOfferwall by survey_number, company_id \n $task->getOfferwall();"]      
            B<-.->tb2[(joint_d_offerwalls)]
            B-->C[4. get JointDRelationResearch by joint_d_offerwall_id ]
            C<-.->tb3[(joint_d_relation_research)]
            C-->D{"task_meaning == TASK_MEANING_MATTER_START \n AND \n task_status == TASK_STATUS_COMPLETE_MATTER"}
            D-->|true|CR
            subgraph CR["5. Execute handling createEnquetes"]
                direction TB
                E["5.1 Update JointDTask status to TASK_STATUS_EXEC_ENQUETE"]
                E-.->tb[(joint_d_tasks)] 
                E-->getEx[5.2 Get Exclusion by jointDOfferWallId]
                
                getEx-.->tb1[(joint_d_survey_exclusions)] 
                getEx-->ReqData[5.3 createReqDataObjectsForEnquete]
                ReqData-->G1
                subgraph G1[5.4 createEnquete]
                    cE[create Enquete]-.->net_dev_api["net_dev_api"]
                end 
                G1 --> H["5.5 check Result and set successFlag by createEnqueteResult"]
                H --> |successFlag=true| H1["5.5.1 Update JointDTask status by taskStatus"]
                H1<-.->tb6[(joint_d_tasks)] 
                H --> |successFlag=false| H2["5.5.2 Update JointDTask status to TASK_STATUS_ADD_QUOTA"]      
                H2<-.->tb7[(joint_d_tasks)]
            end
            CR-->F[6. End ForEach]
        end

            foreach1 --->END(((End)))
```

---
    1. Get all tasks (task_status < 90) by companyId from MC
    // 処理対象となるJointDTaskの会社IDをセット
     $this->JointDTask->setTargetCompanyId($this->params['company']);
     $tasks = $this->JointDTask->getQueueTasks();
---
    2. process each $task
     foreach ($tasks as $task)
---
    3. Get JointDOfferwall by survey_number, company_id
    // survey_number = $task -> survey_number
    // company_id = $task -> company_id
     $offerwall = $task->getOfferwall();

---
    4. Get JointDRelationResearch by joint_d_offerwall_id
    // joint_d_offerwall_id = $offerwall -> id
     $research = $offerwall->getResearch();
---
    5. Execute handling createEnquetes
    
     If($task->task_meaning != JointDTask::TASK_MEANING_MATTER_START) {
      If($task->task_status == JointDTask::TASK_STATUS_COMPLETE_MATTER) {
        // 5.1 Update JointDTask status to TASK_STATUS_EXEC_ENQUETE
        $this->_updateTask($taskId, JointDTask::TASK_STATUS_EXEC_ENQUETE);

        // 5.2. Get Exclusion by jointDOfferWallId
        $exclusionInfo = $this->Exclusion->getExclusionInfo($offerwall->company_id, $offerwall->id);

        // 5.3. createReqDataObjectsForEnquete      
        $reqDataObjects = $offerwall->createReqDataObjectsForEnquete($exclusionInfo);
        try {
            $successFlag = true;
            // 5.4. create Enquetes
            $createEnqueteResult = $this->GmorNetDevApiAdapter->createEnquete($reqData);
            //If no randomizations are open, set TASK_STATUS to 90 (processed)
            if (empty($createEnqueteResult->enq_ids)) {
                $taskStatus = JointDTask::TASK_STATUS_COMPLETE; 
                continue;
            }
            // The allocation ID list is registered for distribution processing. And also update EnqID
            $successFlag = $this->_createEnqIdForOrders($createEnqueteResult->enq_ids, $offerwall->id, $relationEnqueteId);
            // If successful, set TaskStatus = 60
            if ($successFlag) {
                $taskStatus = JointDTask::TASK_STATUS_EXEC_ORDER; // 配信作成中
            }
        } catch (Exception $e) {
            $successFlag = false;
        }
        // End foreach
        if ($successFlag) {
            if ($taskStatus ==  JointDTask::TASK_STATUS_ADD_QUOTA) {
                $this->_updateTask($taskId, JointDTask::TASK_STATUS_REOPEN); 
            } elseif ($taskStatus == JointDTask::TASK_STATUS_EXEC_ORDER) {
                $this->_updateTask($taskId, JointDTask::TASK_STATUS_EXEC_ORDER); 
            } else {
                $this->_updateTask($taskId, JointDTask::TASK_STATUS_COMPLETE); 
            }
        } else {
            $this->_updateTask($taskId, JointDTask::TASK_STATUS_ADD_QUOTA);
            return false;
        }
        return true;
      }

     }
---
---
    public function _updateTask($taskId, $taskStatus) {
        /** @var JointDTaskEntity $entity */
        $entity = $this->JointDTask->entity();
        $entity->id = $taskId;
        $entity->task_status = $taskStatus;
        $entity->save(true, ['task_status']);
        return $this->_setQueueTask($entity);
    }
---
