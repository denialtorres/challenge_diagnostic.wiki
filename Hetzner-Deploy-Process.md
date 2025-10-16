got to
https://console.hetzner.com/projects

and create a new project

<img width="830" height="278" alt="image" src="https://github.com/user-attachments/assets/18c9201d-bdcd-4913-906d-aba6f42057d3" />


inside the project, 
Click in `Create Resource` and the `Server`

<img width="446" height="529" alt="Screenshot 2025-10-16 at 3 22 13 p m" src="https://github.com/user-attachments/assets/529b7c72-7a50-4121-9e01-7f66e56e5ecc" />


Select the following settings

<img width="888" height="865" alt="Screenshot 2025-10-16 at 3 25 32 p m" src="https://github.com/user-attachments/assets/677a1842-6bf4-4ca4-a6ac-d0102699c088" />


### Generate a SHH key

click in Add SSH key

<img width="994" height="350" alt="image" src="https://github.com/user-attachments/assets/38fb49e2-363c-4d66-9cb7-fb60504c69f0" />

in your local computer run 

```bash
cd ~/.ssh
ssh-keygen -t ed25519 -C "denial.torres@gmail.com" -f ~/.ssh/id_ed25519_hetzner
cat id_ed25519_hetzner.pub
ssh-add ~/.ssh/id_ed25519_hetzner
```

and paste the result inside the ssh input


With the new server created add the public ip address

<img width="930" height="177" alt="image" src="https://github.com/user-attachments/assets/3da1b6dd-6fdc-40bf-a2fa-51f13d7119f1" />


and test the connection by running
```
 ssh -i ~/.ssh/id_ed25519_hetzner root@178.156.177.178
```

<img width="726" height="190" alt="Screenshot 2025-10-16 at 3 43 23 p m" src="https://github.com/user-attachments/assets/4c583ba8-ba98-4a3b-95cc-84dface36437" />

### Kamal configuration

go to 
https://github.com/denialtorres/kabanapp/pull/22/files

and change your local files based on what is included in this commit 

once that you are already finished to configure your files
commit them and run

```
➜ dotenv kamal setup
```

and let kamal finish the installation process 

<img width="1229" height="653" alt="Screenshot 2025-10-16 at 4 23 12 p m" src="https://github.com/user-attachments/assets/41d7170b-9c67-470d-8685-ae3340fd587f" />

