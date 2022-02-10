 
# Testing

## Config in test
### Modify config 
          Holders.grailsApplication.config.outlook.clientId = "GUUNAR5" 
### Get at application
          grails.util.Holders.grailsApplication.domainClasses.find{
              it.shortName == 'User'}

 ###  Use db in memory to run tests

     @shared Sql sql = Sql.newInstance(“jdbc:h2:mem:” , “org.h2.Driver”)


### Mocking service and then method call, setting dummy data for the return(put in test method)

   controller.openweathermapService = Mock(OpenweathermapService)

  controller.openweathermapService.currentWeatherByGeoID(_) >> currentWeather

###  Mocking Service used in a service you are testing(put at beginning of the  test class)

§   Closure doWithSpring() {{ ->
              assessmentOrderService AssessmentOrderService
   }}

AssessmentOrderService assessmentOrderService

###  Mocking Method in service you are testing

   [service/controller/domain].metaclass.[method] = {[arguments] -> [what to return]}

###      Mocking method in domain

   [service/controller/domain].metaclass.’static’.[method] = {[arguments] -> [what to return]}

 

 

## Using Test Data

  Pluggin for using test data builder [BuildTestData](http://plugins.grails.org/plugin/longwa/build-test-data)

 import grails.buildtestdata.mixin.Build

@Build([Job, Tag, Type, Publisher])
class StatisticsServiceSpec extends Specification implements AutowiredTest, DataTest, BuildDataTest, ServiceUnitTest<StatisticsService>, GrailsWebUnitTest{

    def setupSpec(){
        mockDomain Job
        mockDomain Tag
        mockDomain Type
        mockDomain Publisher
    }
    def setup() {
    }

    def cleanup() {
    }

    void "get top publishers when we don't have nothing in our system"() {
         given: "when we don't have any job published"

         when: "we get top publishers"
         def publishers = service.getTopPublishers()
         then:"we will see 0 publishers"
         publishers.size() == 0
         }

    void "get top publishers when we have multiple jobs published by the same publisher"() {
        given: "when we have one 2 jobs published by the same publisher"
        def tag = Tag.build()
        def type = Type.build()
        def publisher = Publisher.build()
        Job.build(publisher: publisher, type: type, tags: [tag])
        Job.build(publisher: publisher, type: type, tags: [tag])

        when: "we get top publishers"
        def publishers = service.getTopPublishers()
        def pair = publishers.find { key, value -> key.name.equals(http://publisher.name ) }
        then:"we will see 2 publishers"
        publishers.size() == 1
        pair?.value == 2
    }

}

 

Different ways to build

               def intviewModel = TestData.build(InterviewModel)
 
 

                use- implements BuildDomanTest< >  instead of DomainUnitTest < >

       def y = InterviewModel.build(source: Source.TBSIX)

       def z = build(InterviewModel, source: Source.TBSIX)

 

# Creating Criteria

static dropdownList(def getActive = false, def excludeClient = null)   {
    def clientSetupList = createCriteria().list() {
        resultTransformer(CriteriaSpecification.ALIAS_TO_ENTITY_MAP)
        projections {
            property('id', 'id')
            property('clientName', 'clientName')
            property('clientId', 'clientId')
            property('isActive', 'isActive')
        }
        cache true
        if (getActive) eq('isActive', true)
        if (excludeClient) ne('clientName', excludeClient)
        order('clientName', 'asc')
    }

    return clientSetupList
}

 

·       Where using a not in and deleteAll()

 

·   UserGroupAssessmentOrder.where {
    userGroupId == ug.id
    not { 'in' ('assessmentOrderId' , command.assessmentOrderIds.collect{(Long) it} )}
}.deleteAll()

   def results = Person.withCriteria {

      notIn "firstName", Person.where { age < 18 }.firstName

   }

 

# Chain where query

 

    def templateIdQuery = InterviewModel.where {
        source == source
        sourceId == sourceId
    }.templateId

    def templateContentQuery = TemplateContent.where {
        templateId == templateIdQuery
        themeStringId == coreTextStringId
        type == StringType.THSMY
    }.contentStringId

    TextString.where {
        id == templateContentQuery.find()
    }.en.find()
}

 

 

·       Using HQL(hibernate query language) in findall



#  USING HQL for execute query

  def query = """
    select new Map(ug.id as id, ug.name as name, ug.interviewModelId as interviewModelId,
    ug.visibility as visibility, ug.lastUpdated as lastUpdated, COUNT(ugao.id) as assessmentCount )
    from UserGroup ug 
    LEFT JOIN UserGroupAssessmentOrder ugao ON ug.id= ugao.userGroupId
    where ug.userId = :userId and ug.type = :type 
    GROUP BY ug.id 
    ORDER BY ug.name"""

def groups = UserGroup.executeQuery(query , [userId : principalUser?.id, type: UserGroupType.RESULTGROUP])

  

#     Creating criteria with a join and row count

  UserGroup.createCriteria().list() {
    resultTransformer(CriteriaSpecification.ALIAS_TO_ENTITY_MAP)
    createAlias('groupAssessmentOrders', 'groupAssessmentOrders', JoinType.LEFT_OUTER_JOIN)
    projections {
        groupProperty('id', 'id')
        property('name', 'name')
        property('interviewModelId', 'interviewModelId')
        property('visibility', 'visibility')
        property('lastUpdated', 'lastUpdated')
        rowCount('groupAssessmentOrders')
    }

        eq('type', UserGroupType.RESULTGROUP)
    eq('userId', principalUser?.id)

}

# WHERE QUERY WITH DETACHED CRITERIA AND PROP PROJECTION JOINS

              //subquery find users with managers whose name is like the search string
             //query use list from subquery to find all users and create map to match filtered users search
          def queryByManagerName(String searchString, List<Long> filteredUsers, sort, order, _clientSetupId, statusFilters, unassignedManagerFilter, 
        unassignedAssessmentFilter) {
         def (firstNameSearch, lastNameSearch, rest) = searchString?.tokenize()
         def stringToRegex = { string -> string ? "^${string}.*" : null }
 
         def managerQuery = UserRelationship.whereAny {
             manager {
                 firstName ==~ ~/${stringToRegex(searchString)}/ ||
                 lastName ==~ ~/${stringToRegex(searchString)}/
             }
 
             manager {
                 firstName ==~ ~/${stringToRegex(firstNameSearch)}/ &&
                 lastName ==~ ~/${stringToRegex(lastNameSearch)}/
             }
 
             if (filteredUsers) {
                 not { 'in'('user.id', filteredUsers.collect { (Long) it }) }
             }
 
         }.join('user').distinct('user.id')
 
         DetachedCriteria<User> detachedUserQuery = User.where {
             id in managerQuery
             projections {
                 distinct('id')
                 property('username')
                 property('clientSetupId')
                 property('email')
                 property('firstName')
                 property('lastName')
                 property('userMetadata')
                 property('lastLogin')
                 property('pictureUrl')
             }
         }
 
         if (_clientSetupId) {
             detachedUserQuery.eq('clientSetupId', _clientSetupId)
         }
 
         if (unassignedManagerFilter || unassignedAssessmentFilter) {
             def userIdsWithManager = getClientUserIdsWithManagers(_clientSetupId)
             detachedUserQuery.or {
                 if (unassignedManagerFilter) {
                     if (userIdsWithManager) {
                         not {
                             'in'('id', userIdsWithManager)
                         }
                     }
                 }
 
                 if (unassignedAssessmentFilter) {
                     def userIdsWithAssessment = getClientUserIdsLinkedToAssessments(_clientSetupId)
                     if (userIdsWithAssessment) {
                         not {
                             'in'('id', userIdsWithAssessment)
                         }
                     }
                 }
             }
         }
 
         detachedUserQuery.sort(sort, order)
                          .collect { [id: it[0], username: it[1], clientSetupId: it[2], email: it[3], firstName: it[4], lastName: it[5], userMetadata: 
         it[6], lastLogin: it[7], pictureUrl: it[8]] }
         }

 

#  Grails with React app

 

 ./gradlew server:bootRun

 ./gradlew client:start

   

./gradlew bootRun -parallel

 

#  ASYNC

 def resendRegistrationEmailAndLockUserAccount(def userList) {

        def emailsSent = []

        def emailsNotSent = []

        def nThreads = Runtime.getRuntime().availableProcessors()

        def size = (userList.size() / nThreads).intValue()

        def promises = []


        withPool nThreads, {

            userList.collate(size).each { subList ->

                def promise = task {

                    subList.each {userInstance ->

                        User.withTransaction {

                            def auth0Response = sendRegistrationEmail(userInstance)


                            if (auth0Response.type == "success")

                            {

                                emailsSent << userInstance.email

                                userInstance.inAdminResetProcess = true

                                userInstance.save(flush: true)

                                userInstance.setActive(true)

                            }

                            else

                            {

                                emailsNotSent << userInstance.email

                            }

                        }

                    }

                }

                promises.add(promise)

            }

            waitAll(promises)

        }


        return ["emailsSent" : emailsSent, "emailsNotSent" : emailsNotSent]

    }

 

 

# JSON to javascript

var catalogsByType = null;
<g:applyCodec encodeAs="none">
    catalogsByType = ${resultCatalogs.catalogsByType as grails.converters.JSON};
</g:applyCodec>

 

<script>

    var data = ${raw(data)};

</script>

 

# Using messageSource

     [i18n Docs](https://docs.grails.org/4.0.1/guide/i18n.html)

 messageSource.getMessage('batch.user.registration.confirmation.message', [jobId as String].toArray() , LocaleContextHolder.locale)


# JSON Parser EX

def json = '''{

                  "markings": {

                      "headMarkings": "Brindle",

                      "leftForeMarkings": "",

                      "rightForeMarkings": "sock",

                      "leftHindMarkings": "sock",

                      "rightHindMarkings": "",

                      "otherMarkings": ""

                   }

                }'''

 

def jsonObj = grails.converters.JSON.parse(json)

//This is your JSON object that should be passed in to the method

print jsonObj //[markings:[rightForeMarkings:sock, otherMarkings:, leftForeMarkings:, leftHindMarkings:sock, rightHindMarkings:, headMarkings:Brindle]]

 

def jsonStr = jsonObj.toString()

//This is the string which should be persisted in db

assert jsonStr == '{"markings":{"rightForeMarkings":"sock","otherMarkings":"","leftForeMarkings":"","leftHindMarkings":"sock","rightHindMarkings":"","headMarkings":"Brindle"}}'

 

//Get back json obj from json str

def getBackJsobObj = grails.converters.JSON.parse(jsonStr)

assert getBackJsobObj.markings.leftHindMarkings == 'sock'

 

# adding plugins in multi project build

[My Example](https://github.com/14paxton/Grails4App/blob/task2-create-react-app/app-web/settings.gradle)

1. add to settings.gradle

`      include 'client', 'server'`
      `rootProject.name = 'app-web'`
      `include ':mod-domain', ":mod-mobile"``
      `project(':mod-domain').projectDir = new File(settingsDir, '../mod-domain')`
      `project(':mod-mobile').projectDir = new File(settingsDir, '../mod-mobile')`

2. add to build.gradle

    grails {
    plugins {
        compile project(":mod-domain")
        compile project(":mod-mobile")
    }
    }
    compile project(':mod-domain')

# Tidbit
## Render grails tags to return in controller

        render  g.select(from: languages, optionKey: "key" , optionValue: "value",  name: "languageChoice",
        class:"form-control", value: assessmentLanguage)

## save grails tag in variable and render on page 
    `${yourTag.encodeAsRaw()}`

 or `${raw(user.description)}`

 

 

# Liquibasehttps://grails-plugins.github.io/grails-database-migration/3.0.x/index.html

## clear liquibase checksums

   `grails dbm-clear-checksum`

## clear liquibase locks

 ` grails dbm-release-locks`

 

## ignore checksums in liquibase

 ` validCheckSum 'any'`

# GRAILS TYPE Converters

            Convert and check type in controller

            [TypeCheck](http://docs.grails.org/latest/guide/theWebLayer.html#typeConverters)

`param.short(...)`
`param.byte(...)`
`param.long(...)`
`param.double(...)`
`param.boolean(...)`

# Set system properties

## Now we can invoke the run or bootRun tasks with Gradle:

$ gradle -Dsample.message=cool run

## Or we can execute the run-app command with the grails command:

grails> run-app -Dsample.message=cool
 

# User Domain reference , when hibernate id is already being used

 class UserGroupShare {

    Long userGroupId
    Long userId
    String email
    String encryptedId
    Boolean revoked = Boolean.FALSE
    Date dateCreated
    Date lastUpdated
   
    static belongsTo = [userGroup : UserGroup]

    static constraints = {
        userGroupId unique: 'userId'
        email nullable: true
        encryptedId nullable: true
    }

    static mapping = {
        //can keep userGroupId column, and create usergroup parent reference without creating new db column
        //need to use foreign Key reference to save
        userGroup insertable: false
        userGroup updateable: false
    }

    

# Custom JVM args

set jvm args in build.gradle   bootRun{}

jvmArgs = ["-server",

                "-XX:ReservedCodeCacheSize=2g",

                "-XX:NewRatio=3",

                "-XX:ActiveProcessorCount=12",

                "-Xss16m",

                "-XX:+UseConcMarkSweepGC",

                "-XX:+CMSParallelRemarkEnabled",

                "-XX:ConcGCThreads=4",

                "-XX:+AlwaysPreTouch",

                "-XX:+TieredCompilation",

                "-XX:+UseCompressedOops", "-Xdebug", "-Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=5005", "-Xmx8g",

        ]

# set remote connection

           

Brandon Paxton > Grails Notes > Picture1.png
Use runapp then hit debug for remote connection

grailsw dev -Dgrails.AWS_REGION=us-west-2  -Dgrails.AWS_PROFILE=dev run-app --stacktrace -verbose

 