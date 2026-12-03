# lab_68C6A2B4 : Employee database
int main(void)
{
  struct Employee emp[MAX_NUM_EMPLOYEE];
  for(int i = 0; i < MAX_NUM_EMPLOYEE; i++)
  {
    printf("Input details for Employee:\n");'
    printf("Employee ID: ");
    scanf("%d", &emp[i].employeeID);
    printf("Name: ");
    scanf("%s", emp[i].name);
    printf("Salary: ");
    scanf("%f", &emp[i].salary);
  }
  int maxIndex = highestSalary(emp);
  printf("\nEmployee with the Highest Salary:\n");
  printf("Employee ID: %d\n", emp[maxIndex].employeeID);
  printf("Name: %s\n", emp[maxIndex].name);
  printf("Salary: %.2f\n", emp[maxIndex].salary);
  float avg = averageSalary(emp);
  printf("\nThe average salary = %.2f\n", avg);
  return 0;
}
