Although it can't be garenteed that all Service offerings in a particular CSA implimentation will have the same Component Model sitting behind them, this is quite often the case, Many customer begin their CSA cloud Journey with a simple  Server-As-A-Service offering. What that would translate to is a single server offering which the consumer may customize compute, storage and network setttings on initial order, then it would provision the server with those specifications in mind, automating any billing, change management, approval, Server Patching, Server Licensing, Domain registration, monitoring requirements, etc along the way.

With the aforementioned process being full automated there a chance something doesn't quite go to plan, and with so many endpoints to manage, its useful to have some common Identifiers exposed in CSA Operations panel which span across all systems, and for a "Server-As-A-Service" this might commonly be the Server FQDN or its unique IP Address.

In CSA the source of truth of those properties might be inside the CSA component model and exposing these properties to the Operations Panel aswel can become of great benefit, especially when one can quickly filter a hostname back to the CSA Subscription from which it is derived; Here is a how to extend the getsubscription query to achieve that using in CSA Enhance operations:

1. Add the following to clauses to join your a property value to the resultset in the query defined in _pages/getSubs.jsp_
    ```SQL
    INNER JOIN CSA_SERVICE_COMPONENT root_comp on root_comp.UUID=inst.COMPONENT_ROOT_ID
    INNER JOIN CSA_ARTIFACT root_comp_art on root_comp_art.UUID=root_comp.UUID
    LEFT JOIN CSA_SERVICE_COMPONENT first_child on first_child.COMPONENT_PARENT_ID=root_comp.UUID
    INNER JOIN CSA_ARTIFACT first_child_art on first_child_art.UUID=first_child.UUID 
    AND first_child_art.DISPLAY_NAME<>'Server' 
    AND first_child_art.DISPLAY_NAME is not null
    LEFT JOIN CSA_PROPERTY p1serverName on p1serverName.ARTIFACT_ID=first_child.UUID 
    AND p1serverName.name='serverName'
    LEFT JOIN CSA_VALUE v1serverName on v1serverName.PROPERTY_ID=p1serverName.UUID
    ```
The above Select clauses are actually taking a property called _serverName_ from the first children underneath the root composite, the additional DISPLAY_NAME<>SERVER is to ignore a pattern component. The Left Join allows the services which don't have this property to still be selected. Note with this clause if you have multiple servers in a subscription you will have multiple rows in the CSA Enhanced Operations Table.

2. Add the Server Name to the Select fields as v1serverName.value as server_name to give you a complete query looking like the following:

    ```SQL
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
      AND le.callback_bean IN  ('orderOfferingInitializationCallBack',
     'orderOfferingReservationCallBack','orderOfferingDeploymentCallBack')
    INNER JOIN csa_category cat ON art.state_id = cat.uuid
    INNER JOIN csa_category cat2 ON inst.service_instance_state_id = cat2.uuid
    LEFT JOIN csa_category cat3 on le.execution_status_id = cat3.uuid
    LEFT JOIN csa_category cat4 on le.execution_state_id = cat4.uuid
    INNER JOIN csa_person subpers ON sub_view.requested_by_user_id = subpers.uuid
    INNER JOIN CSA_SERVICE_COMPONENT root_comp on root_comp.UUID=inst.COMPONENT_ROOT_ID
    INNER JOIN CSA_ARTIFACT root_comp_art on root_comp_art.UUID=root_comp.UUID
    LEFT JOIN CSA_SERVICE_COMPONENT first_child on first_child.COMPONENT_PARENT_ID=root_comp.UUID
    INNER JOIN CSA_ARTIFACT first_child_art on first_child_art.UUID=first_child.UUID 
    AND first_child_art.DISPLAY_NAME<>'Server' 
    AND first_child_art.DISPLAY_NAME is not null
    LEFT JOIN CSA_PROPERTY p1serverName on p1serverName.ARTIFACT_ID=first_child.UUID 
    AND p1serverName.name='serverName'
    LEFT JOIN CSA_VALUE v1serverName on v1serverName.PROPERTY_ID=p1serverName.UUID
    ORDER BY subscription_start_date, le.updated_on DESC
    ```
3. Add the server_name to the JSON object in _pages/getSubs.jsp_

    ```JAVA
   jsObj.put("server_name",rs.getString("server_name"));
    ```

4. Update the Column definition is _setup.json_ to include the new Server name property.
 
  ```JSON
     {"title": "Server Name",     "data": "server_name"}
   ```
5. Clear Browser cache and refresh the Tool and you should now have a column for the ServerName