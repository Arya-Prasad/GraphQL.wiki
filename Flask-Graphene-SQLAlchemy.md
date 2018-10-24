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
# Schema

## Create GraphQL schema in schema.py

*  ### map `Department` and `Employee` classes to graphene schema objects.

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

* ### Declare different objects on which API can perform queries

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
* ### Add GraphQL mutations

Create file `utils.py` to include a method to convert Graphene inputs to a dictionary object. This also converts global ids into corresponding database ids.

### _Utils.py_

```python
from graphql_relay.node.node import from_global_id

def input_to_dictionary(input):
    '''Method to convert graphene inputs to a dictionary'''

    dict = {}
        
    for key in input:
        #convert graphQL global id to database id
        if key[-2:] == 'id':
            input[key] = from_global_id(input[key])[1]
        dict[key] = input[key]
                
return dict
```

In schema.py add `CreateEmployee` mutation and `mutation` class.

### _schema.py_

```python

#Create generic class for employee attributes
class EmployeeFields:
    name = graphene.String(description="Name of Employee", required = True)
    #hiredOn = graphene.types.datetime.DateTime(description="Hire date")
    department_id = graphene.ID(description = "Global Id of the department of the employee", required = True)

# Arguments to update a person
class CreateEmployeeInput(graphene.InputObjectType, EmployeeFields):
    pass


class CreateEmployee(graphene.Mutation):
    '''Mutation to create employee'''

    employee = graphene.Field(lambda: Employee, description="Employee Created")

    class Arguments:
        input = CreateEmployeeInput(required=True)

    def mutate(self, info, input):
        data = utils.input_to_dictionary(input)
        employee = EmployeeModel(**data)
        db_session.add(employee)
        db_session.commit()

        return CreateEmployee(employee = employee)

# create mutation class     
class Mutation(graphene.ObjectType):
   createEmployee = CreateEmployee.Field()

schema = graphene.Schema(query=Query, mutation=Mutation)

```
# Queries Examples

* ### To list all existing employees with their id, name, hire date and department

```
{
  allEmployees {
    edges {
      node {
        id
        name
        hiredOn
        departmentId
        department {
          id
          name
        }
      }
    }
  }
}
```
* ### To list all departments and employees in each department

```
{
  allDepartments {
    edges {
      node {
        id
        name
        employees {
          edges {
            node {
              id
              name
              hiredOn
             }
           }
         }
      }
    }
  }
}
```

# Mutations Examples

* ### To add an employee

```
mutation {
  createEmployee (input: {
    name: "Arya"
    departmentId: "RGVwYXJ0bWVudDox"
  }) {
      employee {
        name
        departmentId
      }
    }
}
```

# Pagination using Relay Connections

Relay supports a cursor-based pagination using the concept of connections. Relay connections have meta information which can be used by clients to implement more sophisticated pagination.

* Each item in the list is wrapped in an `Edge` type.

* This Edge type expose two fields:
    `node`: Contains information about the actual item.
    `cursor`: Represents the position of that items inside the list

* The connection itself expose a `pageInfo` field which again exposes the following four fields:

    `hasNextPage`: A boolean value that indicates whether the end of the list was reached (only relevant when paginating forward through a list).
    `hasPreviousPage`: A boolean value that indicates whether the beginning of the list was reached (only relevant when paginating backwards through a list).
    `startCursor` & `endCursor`: Represent the cursors that are associated with the first and last edges in the list of edges that’s returned for the current query.

* The connection also exposes a number of different arguments that can be used for slicing and pagination:

    `first` and `last` each accept integer values can be used to slice the list and only ask for a subset of the actual list
    `before` and `after` each accept strings representing the cursor. 

# Pagination Examples

```
{
  department(id:"RGVwYXJ0bWVudDox") {
    id
    name
    employees (first:2 after: "YXJyYXljb25uZWN0aW9uOjI=") {
      edges {
        cursor
        node {
          id
          name
        }
      }
      pageInfo {
        hasNextPage
        startCursor
        endCursor
      }
    }
  }
}
```
Or
```
{
  department(id:"RGVwYXJ0bWVudDox") {
    id
    name
    employees (last:2 before:"YXJyYXljb25uZWN0aW9uOjM=") {
      edges {
        cursor
        node {
          id
          name
        }
      }
      pageInfo {
        hasPreviousPage
        startCursor
        endCursor
      }
    }
  }
}
```