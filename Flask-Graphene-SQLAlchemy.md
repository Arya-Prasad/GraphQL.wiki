The GraphQL API created in this project will expose data coming from an SQLite database stored locally on the machine.

# Database

The database will contain some Department and Employee data stored in 2 different tables.There is a relationship between departments and employees as one department can have one or several persons. It is a "one-to-many" relationship. The department_id column in the employee table will be used as a foreign key of the department table.

## Defining models in models.py
```python
# flask_sqlalchemy/models.py
from sqlalchemy import *
from sqlalchemy.orm import (scoped_session, sessionmaker, relationship,
                            backref)
from sqlalchemy.ext.declarative import declarative_base

# Create database engine to generate and interact with the SQLite file
engine = create_engine('sqlite:///database.sqlite3', convert_unicode=True)

# Create database session object to manage sessions
db_session = scoped_session(sessionmaker(autocommit=False,
                                         autoflush=False,
                                         bind=engine))

# Declarative base class to create database tables and classes
Base = declarative_base()

# To execute graphql queries
Base.query = db_session.query_property()

# Data model configuration for SQLAlchemy to create tables and relationships
class Department(Base):
    __tablename__ = 'department'
    id = Column(Integer, primary_key=True)
    name = Column(String)


class Employee(Base):
    __tablename__ = 'employee'
    id = Column(Integer, primary_key=True)
    name = Column(String)
    hired_on = Column(DateTime, default=func.now())
    department_id = Column(Integer, ForeignKey('department.id'))
    department = relationship(
        Department,
        backref=backref('employees',
                        uselist=True,
                        cascade='delete,all'))

```
## Create GraphQL schema in schema.py

*  map `Department` and `Employee` classes to graphene schema objects.

```python
import graphene
import datetime
from graphene import relay
from graphene_sqlalchemy import SQLAlchemyObjectType, SQLAlchemyConnectionField
from models import db_session, Department as DepartmentModel, Employee as EmployeeModel
import utils

class Department(SQLAlchemyObjectType):
    class Meta:
        model = DepartmentModel
        interfaces = (relay.Node, )


class DepartmentConnection(relay.Connection):
    class Meta:
        node = Department


class Employee(SQLAlchemyObjectType):
    class Meta:
        model = EmployeeModel
        interfaces = (relay.Node, )


class EmployeeConnections(relay.Connection):
    class Meta:
        node = Employee
```

* Declare different objects on which API can perform queries

```python
class Query(graphene.ObjectType):
    node = relay.Node.Field()
    # Allows sorting over multiple columns, by default over the primary key
    all_employees = SQLAlchemyConnectionField(EmployeeConnections)
    # Disable sorting over this field
    all_departments = SQLAlchemyConnectionField(DepartmentConnection, sort=None)

    employee = graphene.relay.Node.Field(Employee)

    department = graphene.relay.Node.Field(Department)


schema = graphene.Schema(query=Query, mutation=Mutation)
```



