 # File-Handling-Operations-
To develop a menu-driven C program that performs basic file operations—writing, reading, appending, and displaying file contents—while ensuring proper error handling and user-friendly interaction
   #include <stdio.h>
  
   #include <stdlib.h> 
  
   int main()
  
  {
    FILE *fp;
    int choice;
    char filename[] = "data.txt";
    char text[200];
    int ch; 

    while (1)
    {
        printf("\n______MENU______");
        printf("\n1.Write to data.txt(fprintf)");
        printf("\n2.read from the data.txt(fscanf)");
        printf("\n3.display data.txt (fgetc-char by char)");
        printf("\n4.Exit");
        printf("\n Enter your choice:");
        
       
        if (scanf("%d", &choice) != 1) {
            printf("Invalid input. Please enter a number 1-4.\n");
         
            while(getchar() != '\n'); 
            continue; 
        }
        
        // Clear the newline character left by scanf
        while (getchar() != '\n');

        switch (choice)
        {
        case 1:
           
            fp = fopen(filename, "w"); 
            if (fp == NULL)
            {
               
                fprintf(stderr, "Error opening file %s!\n", filename); 
                break;
            }
            printf("Enter text to write (max 199 chars):\n");
          
            if (fgets(text, 200, stdin) == NULL) {
                printf("Error reading input.\n");
                fclose(fp);
                break;
            }
            fprintf(fp, "%s", text);
            fclose(fp);
            printf("Data written to data.txt\n");
            break; 
        case 2: 
            fp = fopen(filename, "r");
            if (fp == NULL)
            {
                fprintf(stderr, "%s not found or error opening!\n", filename);
                break;
            }
            printf("\n___Reading using fscanf____\n");
            
            while (fgets(text, 200, fp) != NULL)
            {
                printf("%s", text); 
            }
            fclose(fp);
            break;

        case 3:
            fp = fopen(filename, "r");
            if (fp == NULL)
            {
                fprintf(stderr, "%s not found or error opening!\n", filename);
                break;
            }
            printf("\n----Displaying character by character--------\n");
            while ((ch = fgetc(fp)) != EOF)
            {
                putchar(ch); 
            }
            fclose(fp);
            break;

        case 4:
            printf("Exiting..\n");
           return 0;
            
        default:
            printf("Invalid choice!\n");
        }
    }
   
    return 0; 
}

