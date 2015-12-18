Although it can't be garenteed that all Subscriptions in CSA will have the same Component Model behind them, this is quite often the case, Many customer begin their cloud Journey with a simple "Server-As-A-Service" what that means is that CSA would typically offer options for the consumer to customize compute, storage and network setttings. Then it would build the server with those requirements in mind, automating any billing, changemanagement, Server Patching, Server Licensing, Domain registration, monitoring requirements, etc.

With so many endpoints to manage, when something goes wrong, its useful to have some common Identifiers exposed in CSA which span across all systems, for a "Server-As-A-Service" this might commonly be the Server FQDN or its unique IP Address.

Exposing these properties to the Operations Manager can become of great benefit, especially when he can link from a hostname back to the CSA Subscription from which it is derived; And here is a way to achieve that.
´´´SQL
SELECT 
	sub_view.subscription_id,
	sub_view.subscription_name,
	v1serverName.value as server_name,
	inst.uuid as instance_id,
	art.display_name as instance_name,
	sub_view.subscription_start_date,
	sub_view.subscription_end_date,
	sub_view.subcription_owner_group,
	sub_view.subscription_status,
	sub_view.requested_by_user,
	sub_view.requested_by_user_email,
	sub_view.catalog_id,
	subpers.user_name,
	sub_view.organization_name,
	sub_view.service_offering_name,
	cat.display_name as artifact_state,
	cat2.display_name as instance_state,
	cat3.display_name as lifecycle_status,
	art2.icon_url,
	service_offering_name,
	sub_view.organization_name,
	sub_view.organization_id
	FROM rpt_user_subscription_v sub_view
	INNER JOIN csa_service_instance inst ON inst.subscription_id = sub_view.subscription_id
	INNER JOIN csa_artifact art ON inst.UUID = art.UUID
	INNER JOIN csa_artifact art2 ON sub_view.subscription_id = art2.UUID
	LEFT JOIN csa_lifecycle_ex_record le on inst.UUID = le.service_instance_id
	  AND le.reverse='0' AND le.callback_pending='1' 
	  AND le.callback_bean IN ('orderOfferingInitializationCallBack','orderOfferingReservationCallBack','orderOfferingDeploymentCallBack')
	INNER JOIN csa_category cat ON art.state_id = cat.uuid
	INNER JOIN csa_category cat2 ON inst.service_instance_state_id = cat2.uuid
	LEFT JOIN csa_category cat3 on le.execution_status_id = cat3.uuid
	LEFT JOIN csa_category cat4 on le.execution_state_id = cat4.uuid
	INNER JOIN csa_person subpers ON sub_view.requested_by_user_id = subpers.uuid
	INNER JOIN CSA_SERVICE_COMPONENT root_comp on root_comp.UUID=inst.COMPONENT_ROOT_ID
	LEFT JOIN CSA_SERVICE_COMPONENT first_child on first_child.COMPONENT_PARENT_ID=root_comp.UUID
	LEFT JOIN CSA_PROPERTY p1serverName on p1serverName.ARTIFACT_ID=first_child.UUID and p1serverName.name='serverName'
	LEFT JOIN CSA_VALUE v1serverName on v1serverName.PROPERTY_ID=p1serverName.UUID
	ORDER BY subscription_start_date, le.updated_on DESC
´´´