 

Adding DB connection

In application.yml you can add to  dataSource above environments to establish connection

dataSource:
    pooled: true
    jmxExport: true
    driverClassName: com.mysql.jdbc.Driver
    username: root
    password: 'computer'

Or/and update update an  environment

environments:

    development:

        dataSource:

            dbCreate: update

            url: jdbc:mysql://localhost:3306/mytest
 
 
production:

    dataSource:

        pooled: true

        dbCreate: update

        url:  jdbc:mysql://localhost:3306/jobboard

        driverClassName: com.mysql.jdbc.Driver

        dialect: org.hibernate.dialect.MySQL5InnoDBDialect

        username: root

        password: 'computer'

        properties:

            jmxEnabled: true

            initialSize: 5

            maxActive: 50

            minIdle: 5

            maxIdle: 25

            maxWait: 10000

            maxAge: 600000

            timeBetweenEvictionRunsMillis: 5000

            minEvictableIdleTimeMillis: 60000

            validationQuery: SELECT 1

            validationQueryTimeout: 3

            validationInterval: 15000

            testOnBorrow: true

            testWhileIdle: true

            testOnReturn: false

            jdbcInterceptors: ConnectionState

            defaultTransactionIsolation: java.sql.Connection.TRANSACTION_READ_COMMITTED
 
a.       For dbCreate there are 4 values

create - On startup of your application, this will drop and recreate your schema. This will make sure that you will always have a clean table structure, and all your data is reset on every startup. This is ideal when you are in the early stages of the project and heavily modifying your data model. You will need to spend more time on your Bootstrap though, to create all background data that you need.

create-drop - This will behave exactly like create when starting up your application, with addition that it will drop all your tables when the application is shut down properly or gracefully. I have no idea why you would need to do this. I would prefer the create method, because you still have the chance to inspect your database after stopping your application.

update - This will not your schema or any of your tables, but will instead try to synch the database with your current data model. This is done by adding the missing tables or columns to your database. In my testing, this will not drop tables or columns from the database when you removed their corresponding items in the data model. It does not guarantee a clean table representation of your data model. This however is ideal when you are in the middle of development, where it is not practical to put most of your test data in the Bootstrap.

validate - this will not alter your database, but will just compare your data model with the database on start up. And create warnings if necessary. This is ideal when deploying to production environment.

Add the mysql deps as 

runtime in the dependencies of your build.gradle. E.g.

a.       runtime 'mysql:mysql-connector-java:5.1.36'

Add Spring Security

For installing the Spring Security plugin we have to add a new dependency in build.gradle 1 compile 'org.grails.plugins:spring-security-core:3.2.3'

grails s2-quickstart app.admin.security User Role

plugin repo, create and modify views/login/auth.gsp for custom login

a.       https://github.com/grails-plugins/grails-spring-security-core/blob/master/plugin/grails-app/views/login/auth.gsp

 

plugin for spring security ui

compile 'org.grails.plugins:spring-security-ui:4.0.0.M1'

to use go to securityInfo/config

 

 

 

 

 

 

How To Check If Environment is Test, Development, or Production in Grails

Mar 05, 2014 Snippet 1 comments

Sometimes it is very helpful to execute some code depending on which environment you are in. For example, you may want to insert test data inside Bootstrap when you run the application in development mode, but not in production mode. 
This is simple in Grails on different sections of your application. 

Build.gradle


if (!project.hasProperty('grailsEnv') || project.grailsEnv.equals('prod')) {
//
}else{
//
}

Bootstrap

As discussed above, it is common practice to insert different set of data in Bootstrap depending on the environment you are currently running. This is the sample code. 

import grails.util.Environment

class BootStrap {

    def init = { servletContext ->

        if (Environment.current == Environment.DEVELOPMENT) {

            // insert Development environment specific code here

        } else

        if (Environment.current == Environment.TEST) {

            // insert Test environment specific code here

        } else

        if (Environment.current == Environment.PRODUCTION) {

            // insert Production environment specific code here

        }

    }

}

Controller

The same code can be used in Controllers 

package asia.grails.myexample

import grails.util.Environment

class SomeController {

    def someAction() {

        if (Environment.current == Environment.DEVELOPMENT) {

            // insert Development environment specific code here

        } else

        if (Environment.current == Environment.TEST) {

            // insert Test environment specific code here

        } else

        if (Environment.current == Environment.PRODUCTION) {

            // insert Production environment specific code here

        }

        render "Environment is ${Environment.current}"

    }

}

View/GSP

In view, we can use the if tag: 

<g:if env="development">

    We are in Development Mode

</g:if>

<g:if env="production">

    We are in Production Mode

</g:if>

<g:if env="test">

    We are in Test Mode                                                                  

</g:if>

http://grails.asia/how-to-check-if-environment-is-test-development-or-production-in-grails

 

 

 

 

Security Role

·         application.groovy  [pattern: '/adminDashboard/**', access: ['ROLE_ADMIN']],

·         in controller  @Secured(['ROLE_USER', 'ROLE_ADMIN'])

·         @Secured("hasRole('ROLE_PERMISSION_ACCESS_ASSESSMENTS')")

·        
@Secured("(hasRole('ROLE_ORDER_SHOW') or hasRole('ROLE_RESULT_SHOW') ) and hasRole('ROLE_PERMISSION_ACCESS_ASSESSMENTS')")

·        
@Secured("hasAnyRole('ROLE_ORDER_SHOW', 'ROLE_RESULT_SHOW') and hasRole('ROLE_PERMISSION_ACCESS_ASSESSMENTS')")

o    

·         in controller body SpringSecurityUtils.ifAllGranted('ROLE_ADMIN')

o   also ifNotGranted(), ifAnyGranted()

·         in views/gsp   <sec:ifLoggedIn>  <sec:ifNotLoggedIn>

·         Check user security roles

o   def user = springSecurityService?.authentication?.details

·         Check security context

o   def authentication = SecurityContextHolder.getContext().getAuthentication()

·         Checking variables in security notation in controller

o   @Secured(closure = {
    def status = ctx.templateService.getTemplate(request.getParameter('id')).status.name()
    (hasRole("ROLE_ADMIN_TP") && status != 'UNPUBLISH' || 'DRAFT')
})

 

 

 

Render GSP

<g:javascript type="text/javascript">
$(document).ready(function(){
$("button.btn-primary").click(function(){
var city = document.getElementById('cityList').value;
$.ajax(
    {url: "${g.createLink( controller:'activeUser', action:'getCurrentWeather')}" ,
type: 'POST',
    data: {cityChoice: city},
success: function(result){
    console.log("here");
$("#curWeather").html(result);
}});
});
});
</g:javascript>

Ajax methods https://www.w3schools.com/jquery/ajax_ajax.asp

Render template in a div

render  template: 'currentWeather', model: [currentWeather: currentWeather]

CACHING/Memory

 

http://gorm.grails.org/6.0.x/hibernate/manual/

Caching is often a good strategy, but remember that caches have expiry parameters so if left idle your app may reload from the DB again. Depending on your cache provider you'll have to tune this, eg For ehcache edit your ehcache.xml in the grails config folder and set (cache name is the same as your Domain class including package name):

<cache name="Country" maxElementsInMemory="1000" timeToIdleSeconds="0" timeToLiveSeconds="0"/>

You should also move the query into a service, the service is by default singleton scoped and the service method also cachable.

An alternative is to store them in application scope such as in your Bootstrap.groovy run the query and assign the results:

servletContext.countries = Country.list()

Retrieve them in the same way, eg

in a controller:

List<Country> countries = servletContext.countries

or gsp:

<g:each var="country" in="${application.countries}">

   ${country}

</g:each>

If you have eager fetching on then you should see no DB hits.

 

You can cache queries such as dynamic finders and criteria. To do so using a dynamic finder you can pass the cacheargument:

def person = Person.findByFirstName("Fred", [cache: true])

You can also cache criteria queries:

def people = Person.withCriteria {

    like('firstName', 'Fr%')

    cache true

}

 

 

SET 2nd LEVEL CACHING

Install plugin in build.gradle

//caching
compile "org.grails.plugins:cache"
compile "org.hibernate:hibernate-ehcache:5.4.4.Final"

 

Update cache in application.yml

hibernate:
    cache:
        queries: false
        use_second_level_cache: true
        use_query_cache: false
        region.factory_class: org.hibernate.cache.ehcache.EhCacheRegionFactory

 

 

 

 

 

Testing

·       @shared Sql sql = Sql.newInstance(“jdbc:h2:mem:” , “org.h2.Driver”)

o  Use db in memory to run tests

·       Mocking service and then method call, setting dummy data for the return(put in test method)

o   controller.openweathermapService = Mock(OpenweathermapService)

o   controller.openweathermapService.currentWeatherByGeoID(_) >> currentWeather

·         Mocking Service used in a service you are testing(put at beginning of the  test class)

§   Closure doWithSpring() {{ ->
              assessmentOrderService AssessmentOrderService
   }}

AssessmentOrderService assessmentOrderService

·         Mocking Method in service you are testing

o    [service/controller/domain].metaclass.[method] = {[arguments] -> [what to return]}

·         Mocking method in domain

o    [service/controller/domain].metaclass.’static’.[method] = {[arguments] -> [what to return]}

 

 

Using Test Data

·          Pluggin for using test data builder http://plugins.grails.org/plugin/longwa/build-test-data

·    import grails.buildtestdata.mixin.Build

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

 

Creating Criteria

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

 

·       Chain where query

 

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

 

o   damList = UserDataAccessModel.findAll("from UserDataAccessModel as u where http://u.user.id in ${idList}").collect {dam -> [userId: http://dam.user.id , damName: dam.dataAccessModel.name]}

 

·       USING HQL for execute query

o    def query = """
    select new Map(ug.id as id, ug.name as name, ug.interviewModelId as interviewModelId,
    ug.visibility as visibility, ug.lastUpdated as lastUpdated, COUNT(ugao.id) as assessmentCount )
    from UserGroup ug 
    LEFT JOIN UserGroupAssessmentOrder ugao ON ug.id= ugao.userGroupId
    where ug.userId = :userId and ug.type = :type 
    GROUP BY ug.id 
    ORDER BY ug.name"""

def groups = UserGroup.executeQuery(query , [userId : principalUser?.id, type: UserGroupType.RESULTGROUP])

o    

·       Creating criteria with a where, and using a list

o   damList = UserDataAccessModel.where { http://user.id in idList}.collect {dam -> [userId: http://dam.user.id , damName: dam.dataAccessModel.name]}

·       Creating criteria with a join and row count

o    UserGroup.createCriteria().list() {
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

 

·       Grails with React app

 

o    ./gradlew server:bootRun

o    ./gradlew client:start

o     

o    ./gradlew bootRun -parallel

 

·         ASYNC

·    def resendRegistrationEmailAndLockUserAccount(def userList) {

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

 

 

JSON to javascript

var catalogsByType = null;
<g:applyCodec encodeAs="none">
    catalogsByType = ${resultCatalogs.catalogsByType as grails.converters.JSON};
</g:applyCodec>

 

<script>

    var data = ${raw(data)};

</script>

 

Using messageSorce

·         https://docs.grails.org/4.0.1/guide/i18n.html

·         messageSource.getMessage('batch.user.registration.confirmation.message', [jobId as String].toArray() , LocaleContextHolder.locale)

JSON Parser EX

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

 

adding plugins in multi project build

https://github.com/14paxton/Grails4App/blob/task2-create-react-app/app-web/settings.gradle

·         add to settings.gradle

include 'client', 'server'

rootProject.name = 'app-web'

include ':mod-domain', ":mod-mobile"

project(':mod-domain').projectDir = new File(settingsDir, '../mod-domain')

project(':mod-mobile').projectDir = new File(settingsDir, '../mod-mobile')

·       add to build.gradle

grails {

    plugins {

        compile project(":mod-domain")

        compile project(":mod-mobile")

    }

}

 

compile project(':mod-domain')

Tidbit
o   Render grails tags to return in controller

§  render  g.select(from: languages, optionKey: "key" , optionValue: "value",  name: "languageChoice",
        class:"form-control", value: assessmentLanguage)

o   save grails tag in variable and render on page ${yourTag.encodeAsRaw()}

§  or ${raw(user.description)}

 

 

Liquibasehttps://grails-plugins.github.io/grails-database-migration/3.0.x/index.html

o   clear liquibase checksums

§  grails dbm-clear-checksum

o   clear liquibase locks

§  grails dbm-release-locks

 

o   ignore checksums in liquibase

§  validCheckSum 'any'

GRAILS TYPE Converters

            Convert and check type in controller

            http://docs.grails.org/latest/guide/theWebLayer.html#typeConverters

param.short(...)
param.byte(...)
param.long(...)
param.double(...)
param.boolean(...)

-Set system properties

                Now we can invoke the run or bootRun tasks with Gradle:

$ gradle -Dsample.message=cool run

Or we can execute the run-app command with the grails command:

grails> run-app -Dsample.message=cool

 

 

-User Domain reference , when hibernate id is already being used

·         class UserGroupShare {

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

o    

Custom JVM args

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

-set remote connection

           

Brandon Paxton > Grails Notes > Picture1.png
Use runapp then hit debug for remote connection

grailsw dev -Dgrails.AWS_REGION=us-west-2  -Dgrails.AWS_PROFILE=dev run-app --stacktrace -verbose

 