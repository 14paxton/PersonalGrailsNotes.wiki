# -HQL query examples-
## SELECT DISTINCT mag FROM Magazine mag

    JOIN mag.articles art

    JOIN art.author auth

    WHERE auth.lastName = 'Grisham'

### may equivalently be expressed as follows, using the IN operator:

## SELECT DISTINCT mag FROM Magazine mag,

    IN(mag.articles) art

    WHERE art.author.lastName = 'Grisham'

# -dataService abstract @Query -

          @Query("""from $AssessmentOrder ao where ao.id = ANY(
          select distinct ugao.assessmentOrderId from $GroupCompareJoinUserGroup as j
          join j.userGroup ug
          join j.groupCompare gc
          join $UserGroupAssessmentOrder as ugao on ug.id = ugao.userGroupId
          where gc = $groupCompare
          )""")
          abstract List<AssessmentOrder> findUserAssessmentOrdersForAssignedGroups(GroupCompare groupCompare)

          @Query("""from $AssessmentOrder ao where ao.id = ANY(
          select distinct ugao.assessmentOrderId from $GroupCompareJoinUserGroup as j
          join j.userGroup ug
          join j.groupCompare gc on gc = $groupCompare
          join $UserGroupAssessmentOrder as ugao on ug.id = ugao.userGroupId
          )""")
          abstract List<AssessmentOrder> findUserAssessmentOrdersForAssignedGroupsJoin(GroupCompare groupCompare)

          @Query("""select distinct ao from $GroupCompareJoinUserGroup j
          join j.userGroup ug
          join j.groupCompare gc on gc = $groupCompare
          join $UserGroupAssessmentOrder  ugao on ug.id = ugao.userGroupId
          join $AssessmentOrder ao on ao.id = ugao.assessmentOrderId
          """)
          abstract Set<AssessmentOrder> findUserAssessmentOrderIdsForAssignedGroupsAss(GroupCompare groupCompare)

# -using Groovy SQL-

       List fetchUsersByNameOrManagerName(String searchString, params) {
        if(!params) return  null
       def (  firstNameSearch,  lastNameSearch,  rest) = searchString?.tokenize()
     //        DataSource dataSource = Holders.grailsApplication.mainContext.getBean('dataSource')
    //        Sql groovySql = new Sql(dataSource)

       String query = """SELECT DISTINCT user.id, user.username, user.client_setup_id, user.email, user.first_name, user.last_name, user.user_metadata, 
       user.last_login, user.picture_url,
                                   manager.first_name AS mgr_first_name, manager.last_name AS mgr_last_name
                          FROM user
                                LEFT JOIN user_relationship as userRelationship on userRelationship.user_id = user.id
                                LEFT JOIN user manager on userRelationship.manager_id = manager.id
                              WHERE ((user.first_name LIKE '%${searchString}%' || user.last_name LIKE '%${searchString}%' || user.email LIKE 
                          '%${searchString}%') ||
                                      (user.first_name LIKE '%${firstNameSearch}%' && user.last_name LIKE '%${lastNameSearch}%')) 
                         UNION
                         SELECT DISTINCT user.id, user.username, user.client_setup_id, user.email, user.first_name, user.last_name, user.user_metadata, 
                         user.last_login, user.picture_url,
                               manager.first_name AS mgr_first_name, manager.last_name AS mgr_last_name
                         FROM user
                               LEFT JOIN user_relationship as userRelationship on userRelationship.user_id = user.id
                               LEFT JOIN user manager on userRelationship.manager_id = manager.id
                               WHERE ((manager.first_name LIKE '%${searchString}%' || manager.last_name LIKE '%${searchString}%') ||
                              (manager.first_name LIKE '%${firstNameSearch}%' && manager.last_name LIKE '%${lastNameSearch}%')) 
                            """

                         groovySql.rows(query, 0, 15)
                         }
 