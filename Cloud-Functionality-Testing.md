# Cloud Functionality Testing
The following documents our testing on the setup of our functional cloud environment.

## Web Services - Working
_With a custom webpage, too!_

Server A
> <img width="831" alt="Screenshot 2024-08-19 at 9 37 38 PM" src="https://github.com/user-attachments/assets/b8a5f03e-856e-40ad-bef1-76550ff17727">
Server B
> <img width="833" alt="Screenshot 2024-08-19 at 9 38 27 PM" src="https://github.com/user-attachments/assets/e0982bda-1d17-4381-ada2-0e27960a9b1b">

***

## File Transfer - Working
A File Created on Server A
> <img width="832" alt="Screenshot 2024-08-19 at 9 38 55 PM" src="https://github.com/user-attachments/assets/eb1f589d-739c-4049-b658-9ba11a74416b">
The File Seen on Server B
> <img width="616" alt="Screenshot 2024-08-19 at 9 39 22 PM" src="https://github.com/user-attachments/assets/460a6f62-3b44-4947-9bb4-d2932d22dca1">

***

## Inter-server Communication - Working
Server A Pinging Server B
> <img width="607" alt="Screenshot 2024-08-19 at 9 40 06 PM" src="https://github.com/user-attachments/assets/fc912a58-51d9-469c-a365-e7e27a9146a0">
Server B Pinging Server A
> <img width="613" alt="Screenshot 2024-08-19 at 9 40 32 PM" src="https://github.com/user-attachments/assets/0786466a-2afb-473c-88fc-9737dab5c437">
Network Connection on Port 80 Working - A to B
> <img width="520" alt="Screenshot 2024-08-19 at 9 41 03 PM" src="https://github.com/user-attachments/assets/315138b7-b481-438c-8cb5-fa5c23fb57b3">
Network Connection on Port 80 Working - B to A
> <img width="518" alt="Screenshot 2024-08-19 at 9 41 34 PM" src="https://github.com/user-attachments/assets/cae44e4f-1822-4fc7-8f62-58df98a9edc1">

***

## Internet Access - Working
Server A
> <img width="831" alt="Screenshot 2024-08-19 at 9 42 09 PM" src="https://github.com/user-attachments/assets/0d1a5cb7-cf12-46b5-8e64-9fa755561cf8">
Server B
> <img width="821" alt="Screenshot 2024-08-19 at 9 42 23 PM" src="https://github.com/user-attachments/assets/33ce809f-8db5-4e19-814b-028451ce2222">

***

## Authentication - Validated
SSH into Server A - A user can only login using an encrypted key
> <img width="829" alt="Screenshot 2024-08-19 at 9 42 58 PM" src="https://github.com/user-attachments/assets/090c69e6-84d9-4572-89b2-ade75a88c5b6">
SSH into Server B - A user can only login using an encrypted key
> <img width="827" alt="Screenshot 2024-08-19 at 9 43 26 PM" src="https://github.com/user-attachments/assets/f74a1730-335a-4f4a-a796-074f660d359c">
Only the authorized user(s) can access the server.
> <img width="351" alt="Screenshot 2024-08-19 at 9 43 44 PM" src="https://github.com/user-attachments/assets/13962f2a-2a85-405f-8ab2-bd8d82d57502">
> <img width="356" alt="Screenshot 2024-08-19 at 9 44 00 PM" src="https://github.com/user-attachments/assets/74debc97-1623-47ab-ab2d-e4e85a14e0c8">
Users with wrong keys are restricted
> <img width="822" alt="Screenshot 2024-08-19 at 9 44 12 PM" src="https://github.com/user-attachments/assets/71cb9a58-0f78-4ce1-aa28-8238d97256dd">



