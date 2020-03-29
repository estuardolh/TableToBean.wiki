## TableToBean wiki

### An example:
Converting a CSV file to Java Bean:

```
./TableToBean.sh input.csv
```

Where input.csv content is:
```
'CAT','AGE','NUMBER','2','how old is cat?'
```

And output file Cat.java will be:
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

Extra notes:
  - Fields order is: Table name, Column name, Oracle Data type.
  - Sorted by Table name is mandatory.
  - It hasn't column's header.
  - Values must be quoted by single quote mark.