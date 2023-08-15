## ER diagram for Ocapi

```mermaid
erDiagram

    enquete_relation {
        int enquete_relation_id(PK)
        int matter_id
        int enquete_id
        varchar(100) regist_user
        datetime regist_date
        varchar(100) update_user
        datetime update_date
    }

    joint_country_information ||--|{ joint_d_country_languages : ""
    joint_country_information ||--|| joint_d_decisions : ""
    joint_country_information {
        int id(PK)
        int company_id
        varchar(5) gmor_country_id
        varchar(20) country_id
        varchar(3) iso_country_id
        varchar(20) language
        varchar(20) note
        tinyint(1) cooperate_flg
        datetime created
    }

    joint_d_country_languages {
        int id(PK)
        int joint_country_information_id
        int code
        varchar(45) name
    }

    joint_d_decisions ||--|{ joint_d_relation_decisions : ""
    joint_d_decisions {
        int id(PK)
        int joint_country_information_id
        int min_total_completes
        int min_total_remaining
        int bid_min_loi
        int bid_max_loi
        decimal min_cpi
        int currency_id
        decimal actual_min_response
        decimal bid_min_ir
        decimal actual_min_ir
        decimal actual_min_conversion
        int actual_min_loi
        int actual_max_loi
        varchar(10) supplier_link_type_code
        varchar(45) languages
        int optimize_device
        varchar(100) study_type
        tinyint(1) is_deleted
        datetime created
        datetime modified
    }

    joint_d_relation_decisions {
        int id(PK)
        int company_id
        varchar(100) survey_number
        int joint_d_decisions_id
        datetime created
        datetime modified
    }

    joint_d_offerwalls ||--|{ joint_d_enq_id_for_orders : ""
    joint_d_offerwalls ||--|| joint_d_relation_researches : ""
    joint_d_offerwalls ||--|{ joint_d_survey_categories : ""
    joint_d_offerwalls ||--|{ joint_d_survey_exclusions : ""
    joint_d_offerwalls ||--|{ joint_d_survey_groups : ""
    joint_d_offerwalls ||--|{ joint_d_relation_enquetes : ""
    joint_d_offerwalls ||--|{ joint_d_survey_qualifications : ""
    joint_d_offerwalls {
        int id(PK)
        int company_id
        varchar(100) survey_number
        varchar(100) survey_name
        varchar(100) survey_sid
        varchar(100) account_name
        int loi
        int bid_loi
        double bid_ir
        int total_remaining
        int country_language_id
        datetime field_end_date
        datetime start_date
        int industry_id
        text live_link
        decimal cpi
        int optimize_device
        int research_type
        char(1) recruiting_flg
        text note
        datetime created
        datetime modified
    }

    joint_d_enq_id_for_orders {
        int id(PK)
        int enq_id
        int joint_d_offerwall_id
        tinyint(1) is_deleted
        datetime created
        datetime modified
    }

    joint_d_relation_researches {
        int id(PK)
        int joint_d_offerwall_id
        int matter_id
        int research_id
        varchar(5) gmor_country_cd
        datetime created
        datetime modified
    }

    joint_d_survey_categories {
        int id(PK)
        int joint_d_offerwall_id
        varchar(100) category_type
        varchar(255) value
        datetime created
        datetime modified
    }

    joint_d_survey_exclusions {
        int id(PK)
        int joint_d_offerwall_id
        varchar(100) exclusion_type
        text value
        datetime created
        datetime modified
    }

    joint_d_survey_groups {
        int id(PK)
        int joint_d_offerwall_id
        bigint group_id
        datetime created
        datetime modified
    }

    joint_d_relation_enquetes ||--|{ joint_d_enquetes_qualifications : ""
    joint_d_relation_enquetes {
        int id(PK)
        int joint_d_offerwall_id
        text outside_enq_id
        int enq_id
        int sample_num
        int remaining_exclusive
        int remaining_shared
        datetime created
        datetime modified
    }

    joint_d_survey_qualifications ||--|| joint_d_enquetes_qualifications : ""
    joint_d_survey_qualifications |o--|{ joint_d_special_questions : ""
    joint_d_survey_qualifications {
        int id(PK)
        int joint_d_offerwall_id
        int question_id
        text options
        varchar(3) logical_operator
        datetime created
        datetime modified
    }

    joint_d_enquetes_qualifications {
        int id(PK)
        int joint_d_relation_enquete_id
        int joint_d_survey_qualification_id
    }

    joint_d_special_projects ||--|{ joint_d_special_questions : ""
    joint_d_special_projects {
        int id(PK)
        int company_id
        varchar(5) country_cd
        varchar(50) pid
        varchar(100) ptitle
        datetime created
        datetime modified
    }

    joint_d_special_questions ||--|{ joint_d_special_answers : ""
    joint_d_special_questions {
        int id(PK)
        int joint_d_special_project_id
        varchar(100) outside_qid
        varchar(255) outside_question_name
        varchar(100) qid
        varchar(255) question_name
        varchar(100) note
        datetime created
        datetime modified
    }

    joint_d_special_answers {
        int id(PK)
        int joint_d_special_question_id
        varchar(50) csv_column_name
        varchar(50) code
        varchar(255) answer_text
        varchar(50) outside_code
        varchar(255) outside_answer_text
        varchar(50) for_api
        varchar(100) note
        datetime created
        datetime modified
    }

    joint_d_survey_statuses {
        int id(PK)
        int company_id
        varchar(100) survey_number
        varchar(100) status
        datetime created
        datetime modified
    }

    joint_d_tasks {
        int id(PK)
        int company_id
        int task_status
        int task_meaning
        varchar(100) survey_number
        varchar(5) gmor_country_cd
        datetime created
        datetime modified
    }

    joint_error_reports {
        int id(PK)
        int company_id
        varchar(255) message
        varchar(255) info1
        varchar(255) info2
        datetime created
    }

    joint_project_length_of_interviews {
        int id(PK)
        int company_id
        varchar(5) gmor_country_cd
        bigint(20) project_id
        int(11) loi
        varchar(100) note
        datetime created
    }

    matter_relation {
        int matter_relation_id(PK)
        int matter_id
        int survey_id
        tinyint(1) survey_status
        varchar(100) regist_user
        datetime regist_date
        varchar(100) update_user
        datetime update_date
    }

    ocapi_research_nm_mst {
        int id(PK)
        int company_id
        varchar(5) gmor_country_cd
        varchar(2) optimize_device
        text title
        datetime created
    }
```