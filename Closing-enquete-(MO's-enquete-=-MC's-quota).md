# Closing enquete (MO's enquete = MC's quota) for MC Overview
- The diagram below corresponds to the flow for JointDSyncNetDevShell.php file (to be created)

# Overall Design

```mermaid
    flowchart
        start([START])
        start -->|params: companyId|A("1. Get all uncompleted tasks (task_status < 90) by companyId from MC \n $this->JointDTask->getQueueTasks();")
        A<-.->tb1[(joint_d_tasks)] 
        A -->foreach1
        subgraph foreach1["2. process each $task"]
            direction TB
            B["3. Get JointDOfferwall by survey_number, company_id \n $task->getOfferwall();"]      
            B<-.->tb2[(joint_d_offerwalls)]
            B -->C["4. Get JointDRelationResearch by joint_d_offerwall_id \n $offerwall->getResearch();"]
            C<-.->tb3[(joint_d_relation_researchs)]
            C --> D{"task_meaning != TASK_MEANING_MATTER_START \n AND \n task_status == TASK_STATUS_QUOTA_CLOSE"}
            D --> |true| closeQuota["5. Execute handling closeQuota"]
            subgraph closeQuota ["5. Execute handling closeQuota"]
            direction TB
                E["5.1. Update JointDTask status to TASK_STATUS_EXEC_QUOTA_CLOSE"]
                E<-.->tb4[(joint_d_tasks)] 
                E --> F["5.2. Get closed JointDRelationEnquete from MC \n $offerwall->getTargetForCloseQuotas();"]
                F<-.->tb5[(joint_d_relation_enquetes)] 
                F --> foreach2  
                subgraph foreach2 ["5.3. Close $quota"]
                direction LR
                    G["Close enquetes"] --> net_dev_api["net_dev_api"]    
                end
                foreach2 --> H{"5.4 Execute close success?"}
                H --> |success| H1["5.4.1 Update JointDTask status to TASK_STATUS_COMPLETE"]
                H1<-.->tb6[(joint_d_tasks)] 
                H --> |failure| H2["5.4.2 Update JointDTask status to TASK_STATUS_QUOTA_CLOSE"]      
                H2<-.->tb7[(joint_d_tasks)]           
            end
            closeQuota-->K("6. End for each")
        end

        foreach1-->End([End])

```

---
    1. Get all uncompleted tasks (task_status < 90) by companyId from MC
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
    5. Execute handling closeQuota
     If($task->task_meaning != JointDTask::TASK_MEANING_MATTER_START) {
      If($task->task_status == JointDTask::TASK_STATUS_QUOTA_CLOSE) {
        // 5.1. Update JointDTask status to TASK_STATUS_EXEC_QUOTA_CLOSE
        $taskId = $task->id
        $this->_updateTask($taskId, JointDTask::TASK_STATUS_EXEC_QUOTA_CLOSE);
        // 5.2. Get closed JointDRelationEnquete from MC
        $result = true;
        try {
            $quotas = $offerwall->getTargetForCloseQuotas();
            // 5.3. Close $quota
            foreach ($quotas as $quota) {
                $updateEnqueteStatusResult = $this->GmorNetDevApiAdapter->updateEnqueteStatus($quota->enq_id, $offerwall->company_id, GmorNetDevApiAdapter::ENQUETE_STATUS_CLOSE);
            }
        } catch (Exception $e) {
            $result = false;
        }
        if ($result) {
            //ステータス処理済
            $this->_updateTask($taskId, JointDTask::TASK_STATUS_COMPLETE);
        } else {
            //APIの結果が一個でも失敗だったらステータスを戻す
            $this->_updateTask($taskId, JointDTask::TASK_STATUS_QUOTA_CLOSE);
        }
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