## TableToBean wiki

### Little example
Converting a CSV file to Java Bean:

```
python TableToBean.py input.csv
```

**input.csv** content:
```
'CAT','AGE','NUMBER','2','how old is cat?'
```

Output **Cat.java**:
```
public class Cat {
	private String age;

	public Cat(String age){
		this.age = age;
	}

	/**
	 * how old is cat?
	 */
	public String getAge(){
		return this.age;
	}

	/**
	 * how old is cat?
	 */
	public void setAge(String age){
		this.age = age;
	}
}
```

Some notes:
  - Fields order is: Table name, Column name, Oracle Data type.
  - Sorted by Table name is mandatory.
  - It hasn't column's header.
  - Values must be quoted by single quote mark.