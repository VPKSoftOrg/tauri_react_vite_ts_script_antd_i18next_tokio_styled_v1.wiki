# 1. Rust needs to be installed, see: [Install Rust](https://www.rust-lang.org/tools/install)
# 2. NodeJs 20+ needs to be installed, see, [Download Node.js®](https://nodejs.org/en/download)
# 3. Install and/or update NPM and Cargo packages by either
   
   ## a. Running the following commands
   
      `npm install`
   
      `cargo install --path ./src-tauri`

   ## b. Running the script that does the same

      Linux and macOS: `./deb_iu`
   
      Windows: `.\deb_iu.ps1`
# 4. Run and debug using [[RustRover](https://www.jetbrains.com/rust/)]
   
   ## a) Open the folder of the application

   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/f4d927fc-50ca-4c8e-a263-e495b281bb5d)
   
   ## b) Run the Dev Server first
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/ad184089-ec76-4e7f-bac5-85b2bf312dce)

   *A log should appear that a Vite is running at port 1420:*
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/df6a98fb-2c7d-442f-b4cd-06e83a65949e)

   ## c) Debug the Tauri application
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/3efd8fe9-86ce-4c17-817a-a7caa3379b87)

   ## d) Set a break point to your Tauri function

   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/c2a4e800-4271-47a3-a12b-2fc93d142bbc)


   *Invoke the greet command from the frontend*
      
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/b5cb557b-2ae3-411b-9d17-91f215c2d24a)

   *The break point was hit with the name submitted in the UI:*
   
   
   ![image](https://github.com/VPKSoftOrg/tauri_react_vite_ts_script_antd_i18next_tokio_styled_v1/assets/40712699/15c7355d-550e-4ce6-8c6d-a2582360a99b)
