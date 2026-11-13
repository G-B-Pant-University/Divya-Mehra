class employee{
    int empId;
    String name;
    String dept;
    
    employee(int empId, String name, String dept){
        this.empId=empId;
        this.name=name;
        this.dept=dept;
    }
    
    void display(){
        System.out.println("Employee-Id: " +" "+ empId  );
        System.out.println("Name: " +" "+ name  );
        System.out.println("Department: " +" "+ dept  );
    }
    
    double salaryCal(){
        return 0;
    }
}


class fullTimeEmp extends employee{
    double basicSalary;
    double bonus;
    
    fullTimeEmp(int empId, String name, String dept, double basicSalary, double bonus){
        super(empId, name, dept);
        this.basicSalary=basicSalary;
        this.bonus=bonus;
    } 
    
    double salaryCal(){
        return basicSalary+bonus;
    }
}



class  partTimeEmp extends employee{
    int hourlyWork;
    double hourlyRate;
    
    partTimeEmp(int empId, String name, String dept, int hourlyWork, double hourlyRate){
        super(empId, name, dept);
        this.hourlyWork=hourlyWork;
        this.hourlyRate=hourlyRate;
    }
    
    double salaryCal(){
        return hourlyWork*hourlyRate;
    }
}



public class payment
{
	public static void main(String[] args) {
		fullTimeEmp f1 = new fullTimeEmp(101, "Diksha", "IT", 32000, 5500);
		f1.display();
		System.out.println("Salary: "+ f1.salaryCal());

    partTimeEmp p1 = new partTimeEmp(601, "Poonam", "HR", 80, 200);
		p1.display();
		System.out.println("Salary: "+ p1.salaryCal());
	}
}
