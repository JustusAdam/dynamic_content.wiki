Database access in dynamic_content is currently achieved using active record like objects. 

The basic implementation of these classes is located in dynct/backend/ar(/base). 

The base class is ARObject, which comes with methods predefined to make its use as easy as possible.

Methods defined for ARObject:
---
`@classmethod`  
`cls.get(**params) -> cls()`

Retrieves one object (cursor.fetchone()) from the table where all params evaluate true (sql 'and' chaining). Returns an object of the class it was called upon instantiated with the query result.  
params: row_name=value

`@classmethod`  
`cls.get_all(sort_by=None, **params) -> [cls()]`

Retrieves all objects matching the `params`, optionally sorted by the parameter `sort_by`, as a list of objects of the class it was called on.

`@classmethod`  
`cls.get_many(range_, sort_by=None, **params) -> [cls()]`

Retrieves `range_` many objects, optionally sorted by `sort_by`, matching all `params` as a list of objects of the class it was called on.

`self.save(**descriptors) -> None`

Saves the current (non default) values for the object in the database. This method try to determine wether the object already exists in the database and either update or insert accordingly. If you want more control you can specifically call `self.update()` or `self.insert()`.  
`descriptors` are optional, if they are specified it will update all rows matching `descriptors` with the current values of the object.

Use of your own tables and ARObjects:
---

Write you own class inheriting from ARObject and define the `__init__` method such that its arguments are the column names of the corresponding database table. Assign each of these parameters to an attribute of the object with the same name.
Overwrite the class attribute `_table` with the name of the corresponding table in the database.

If you want the primary key to be automatically generated (`AUTO_INCREMENT`), assign a default. (The default should be a value that is prohibited for that column, such as None, for `NOT NULL` columns, or negative numbers for `UNSIGNED` columns.)