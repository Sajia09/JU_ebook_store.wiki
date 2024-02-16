# Test Driven Development (TDD)
## Product Construction or Implementation Phase

**Tools**: Visual Studio Code  
**Framework**: Javascript – React  
**Test automation framework**: jest  
**Required Installations**:  
**For Testing**: ```npm install --save-dev jest```  
**For Generating Test Report**: ```npm install jest-html-reporter --save-dev```  

## Flows of Process (FOP)

1. In client-server folder create a ```__test__``` folder to add all the test file  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/dfaaa181-f55d-40d0-b3dc-1f5ad01fd759) 
 
2. Install jest by running the command ```npm install --save-dev jest```  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/5b94fa29-2ae7-416d-b264-f41ee6f87e06) 
 
3. Add ```type = module``` to allow test file to access model and controller files   
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/dfcaf910-2a1c-4613-8bff-90435d7f4245) 
 
4. In ```__test__``` folder create individual unit test file to test individual model and controllers of different features. 
   
**```authController.test.js```**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/f32244f2-cb61-481b-b429-eca0074c43d3) 
   
**```bookController.test.js```**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/88dd2912-65a3-4b19-90d3-0f468da7f4e1)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/ad5a4935-4ebc-41f2-b603-9187c19b9cbb)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/d77b989d-45b6-44fc-88c3-fcbeeb95f720)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/a197c539-e34d-4eb4-b883-bf4c2c5322db)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/ffd3ccf9-2f22-4bdb-b533-4ef3f2c4d792)  

**```reviewController.test.js```**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/083309c7-6118-472c-a852-429144b733f1)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/51f61aea-7ce7-404a-9498-17c6dcf99631)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/90b3557f-2d12-4f2c-a637-af430b051fcb)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/1b3ed8ff-6d4b-45a3-8d78-de761ddf8596)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/839b6895-42b1-4787-ade0-db4a428d7269)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/4d66b9e6-752d-4dcd-89a3-8ea0606e800c)  

**```userController.test.js```**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/b1cfc8ae-6ec2-4e43-9b25-b1885595ce59)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/70ad9461-3c0e-4af4-a727-c4d61b92b1ee)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/ef43ac3e-a9b5-4414-9091-783723a2c824)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/190ecd9b-9aee-43d3-b3d8-36ff75173ab5)
  
**```wishlistController.test.js```**  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/cfd82eb8-83dc-4c0e-bc62-ce47c7c6a180)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/39166807-f779-4e38-bc36-47316bf007af)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/ba3bc491-83db-4056-b8c1-7d95a294b6db) 
 
5. To run individual test file hit the below command in terminal
```npx jest modelnameController.test.js```

6. Checking the individual test report for each controller: hit command

```npx jest bookController.test.js```  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/7cd7de7b-2e7d-4007-8968-ae29adf7efa8) 
 
```npx jest reviewController.test.js```    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/d4840d6f-d91f-4f29-a1f9-fafcbc9360d0) 
 
```npx jest userController.test.js```  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/6c628ea4-5e30-4880-b8b3-037a418e0301)
  
```npx jest wishlistController.test.js```  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/3a95b2f2-e4ba-4059-a501-d89112febacd)  

### Conclusion    
To get the final test report hit the command:  ```npm i jest-html-reporter``` 
 
Here is our final unit testing report    
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/eb0badb0-9273-4a38-ac63-41ecb9bdabdc)  
![image](https://github.com/Sajia09/JU_ebook_store/assets/50767962/b1d5a506-6c87-40be-9d5f-25a1f2aabc32)  




















 
  
