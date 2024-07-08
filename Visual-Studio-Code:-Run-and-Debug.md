# 1. Rust needs to be installed, see: [Install Rust](https://www.rust-lang.org/tools/install)
# 2. NodeJs 20+ needs to be installed, see, [Download Node.js®](https://nodejs.org/en/download)
# 3. Install and/or update NPM and Cargo packages by either
   
   ## a. Running the following commands
   
      `npm install`
   
      `cargo install --path ./src-tauri`

   ## b. Running the script that does the same

      Linux and macOS: `./deb_iu`
   
      Windows: `.\deb_iu.ps1`
# 4. Run and debug using [[Visual Studio Code](https://code.visualstudio.com)]
   ## a) Install the following plugins to Visual Studio Code

* [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
* [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode)

## b) Open the folder of the application

   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/e0f1fc86-17b9-4330-aba5-ff0391dee8b6)

   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/c3d8875d-2d98-4125-8846-dc31452b36cf)
   
   ## c) Debug the Tauri application
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/1f7d7162-f8f4-4f2f-a6d3-1d700e6312c6)

   ## d) Set a break point to your Tauri function
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/49156fd2-0340-4329-8c83-90e92c065b65)


   *Invoke the greet command from the frontend*
      
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/b5cb557b-2ae3-411b-9d17-91f215c2d24a)

   *The break point was hit with the name submitted in the UI:*
      
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/e73031eb-6bcd-462c-bcb2-7a68e657caa5)

