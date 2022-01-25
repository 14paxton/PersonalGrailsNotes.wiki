# -Access to session and hibernate-
## -getting session-

`def sessionFactory`

`def session = sessionFactory?.getCurrentSession()`

`RequestContextHolder.currentRequestAttributes().getSession()`

#  -get hibernate datastore in session- 

##  -Get hibernatedatasource- 

[hibernate datastore ex.](https://guides.grails.org/grails-dynamic-multiple-datasources/guide/index.html  )

    @Autowired
    HibernateDatastore hibernateDatastore

    @Autowired
    DatabaseProvisioningService databaseProvisioningService

    @Listener(User) 
    void onUserPostInsertEvent(PostInsertEvent event) { 
        String username = event.getEntityAccess().getPropertyValue("username")
        DatabaseConfiguration databaseConfiguration = databaseProvisioningService.findDatabaseConfigurationByUsername(username) 
        hibernateDatastore.getConnectionSources().addConnectionSource(databaseConfiguration.dataSourceName, databaseConfiguration.configuration) 
    }

## -get table columns-

hibernateDatastore.getSessionFactory().getClassMetadata(GroupCompare).getProperties().sort()

ctx.sessionFactory.getClassMetadata(Team).attributes.collect{it.name}
## -get data bindings/properties/class/domain table/declared fields-

`def mapping =  org.grails.orm.hibernate.cfg.GrailsDomainBinder.getMapping(UserGroup)`

`sessionFactory.getClassMetadata(Foo).tableName`

`org.grails.orm.hibernate.cfg.GrailsDomainBinder.getMapping(groupCompare.class).class.declaedFields`

## -get a service-



    @Autowired HibernateDatastore hibernateDatastore
    UserDataService userDataService
     
    UserService(HibernateDatastore hibernateDatastore) {
        this.userDataService = hibernateDatastore.getService(UserDataService)
    }