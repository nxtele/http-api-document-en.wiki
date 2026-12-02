# NXCloud Call Center SDK Component Integration Guide（vue3）

#### 1. Installation (npm)

`npm install nx-cc`

Tip: Restart the project after each installation or update.

#### 2. Import the component (Vue 3)

##### main.js

```
import Nxcc from 'nx-cc'
import 'nx-cc/nx-cc.css'
const app = createApp(App)
app.use(Nxcc).mount('#app')
```

##### Import on the target page

```
<nx-dial></nx-dial>
```

#### 3. Custom login page

Place this on the same page as the `<nx-dial></nx-dial>` component.

1. Define a ref

   ```
   html:
   <nx-dial ref="nxcc"></nx-dial>
   script:
   const nxcc = ref();
   return{
    nxcc
   }
   ```

2. Get the CAPTCHA image and key

   ```
   nxcc.value.getVerifys((res) => {
     state.info = {
       image: res.image, // CAPTCHA image
       key: res.key, // CAPTCHA image key
     };
   });
   ```

3. Enter the username, password, and CAPTCHA from the returned image on the custom login page, then sign in

   ```
   const loginInfo = {
       graphVerificationCode: 'CAPTCHA',   // Optional; may be an empty string
       key: 'CAPTCHA image key',   // Optional; may be an empty string
       email: 'Username',
       password: 'Password',
   }
   nxcc.value.loginSaas(postForm);
   ```

4. Login succeeds and the softphone registers successfully

5. After more than three incorrect password attempts, retrieve the CAPTCHA image and key

   ```
   // Event listener triggered after three incorrect password attempts
   <nx-dial ref="nxcc" @loginGetVerify="loginGetVerify"></nx-dial>

   const loginGetVerify = (verifyInfo) => {
     console.log("CAPTCHA image and key", verifyInfo);
   };
   ```

#### 4. Check whether the softphone registered successfully

```
<nx-dial ref="nxcc" @loginOk="loginOk"></nx-dial>

const loginOk = (obj) => {
    console.log(obj.onRegistered) // obj.onRegistered is true when registration succeeds
};
```

#### 5. Softphone status

```
<nx-dial ref="nxcc" @dialStatus="dialStatus"></nx-dial>

const dialStatus = (obj) => {
  console.log('Current status', obj.status)
}
```

| Code | Softphone status                             |
| ---- | -------------------------------------------- |
| 0    | Dialing                                      |
| 1    | Incoming call                                |
| 2    | In a call                                    |
| 3    | Softphone disconnected; refresh to reconnect |
| 4    | Softphone registered                         |
| 5    | Hung up                                      |
| 6    | Account not logged in                        |
| -1   | Softphone registration failed                |

#### 6. Log out

```
<nx-dial ref="nxcc"></nx-dial>

nxcc.value.loginOuts()
```

#### 7. Check whether the token expired or an agent is assigned

```
<nx-dial ref="nxcc" @isLogin="isLogin"></nx-dial>

const isLogin = (obj) => {
  console.log(obj.islogin) // obj.islogin is false when the token has expired
  console.log(obj.isHaveSeat) // obj.isHaveSeat is false when no agent is assigned
};
```

#### 8. Set dial pad visibility and prefill the number

```
<nx-dial ref="nxcc" :paramOptions="paramOptions"></nx-dial>

const paramOptions = {
 visible: false, // Control whether the dial pad is collapsed or expanded
 callee: "12456", // Destination number passed to the dial pad
 countryCode: "852", // Country code passed to the dial pad
 hideDialPad: true, // Control dial pad visibility; true: show, false: hide
 hideCallLog: true, // Control recent calls; true: show, false: hide
 hideTips: false, // Hide registration and reconnect prompts; true: hide, false: show
};
```

#### 9. Dial directly from a custom button

Get the caller number list

```
nxcc.value.getDidExternals((res) => {
  console.log("Caller number list", res)
});
```

```
<nx-dial ref="nxcc"></nx-dial>
let numberOptions = {
  caller: '', // Caller number; leave empty to use a random number
  callee: "85282123931868", // Destination number including country code, for example Hong Kong：852******
  countryCode: "852", // Destination country code
  orderId: "66493f1afaa3",  // Optional custom orderId
}
nxcc.value.getNumToCall(numberOptions); // Start a call
```

#### Code example

```
<template>
  <div class="wrapper">
    <nx-dial ref="nxcc" @isLogin="isLogin" @loginOk="loginOk"></nx-dial>
    <el-dialog
      v-model="dialogVisible"
      title="Tips"
      width="30%"
      :before-close="handleClose"
    >
      <el-form :model="form" label-width="120px">
        <el-form-item label="Account">
          <el-input clearable v-model="form.userName" />
        </el-form-item>
        <el-form-item label="Password">
          <el-input v-model="form.password" type="password" show-password />
        </el-form-item>
        <el-form-item label="CAPTCHA">
          <el-input clearable v-model="form.verify" />
          <img :src="info.image" alt="" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">Cancel</el-button>
          <el-button type="primary" @click="logins" v-loading="dialogLoading"> Log in </el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script>
import { reactive, toRefs, onMounted, ref } from "vue";
import Cookies from "../utils/auth";

export default {
  setup() {
    const nxcc = ref();
    const state = reactive({
      form: {
        userName: "",
        password: "",
        verify: null,
      },
      info: {},
      dialogVisible: true,
      dialogLoading: false
    });

    onMounted(() => {
      // The login dialog can also be opened by a button; this example opens it automatically based on the token
      if(Cookies.getCookie('ccToken')){
        state.dialogVisible = false
      }
      getVerify();
    });

    // Check whether the token has expired
    const isLogin = (obj) => {
      console.log("Logged out", obj.islogin);
      state.dialogVisible = true;
    };

    // Check whether the softphone registered
    const loginOk = (obj) => {
      console.log("Registered", obj.onRegistered);
      if (obj.onRegistered == true) {
        state.dialogLoading = false
        state.dialogVisible = false;
      }
    };

    // Get the image CAPTCHA
    const getVerify = () => {
      nxcc.value.getVerifys((res) => {
        state.info = {
          image: res.image,
          key: res.key,
        };
      });
    };

    // Log in
    const logins = () => {
      state.dialogLoading = true
      let postForm = {
        graphVerificationCode: state.form.verify,
        key: state.info.key,
        email: state.form.userName,
        password: state.form.password,
      };
      nxcc.value.loginSaas(postForm);
    };

    // Call this method on system logout to clear the SDK token
    const loginOut = () => {
      nxcc.value.loginOuts();
    };

    // Start a call directly
    const getNumberToCall = () => {
        let numberOptions = {
        caller: '', // Caller number; leave empty to use a random number
  			callee: "85282123931868", // Destination number including country code, for example Hong Kong：852******
  			countryCode: "852", // Destination country code
  			orderId: "66493f1afaa3",  // Optional custom orderId
        }
        nxcc.value.getNumToCall(numberOptions); // Start a call
    }

    return {
      ...toRefs(state),
      nxcc,
      getVerify,
      logins,
      isLogin,
      loginOk,
      loginOut,
    };
  },
};
</script>

<style scoped lang="scss">
.wrapper {
  height: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 16px;
  color: #fff;
  .left {
    :deep(.el-breadcrumb__inner) {
      color: #fff;
    }
  }
  .right {
    display: flex;
    align-items: center;
    .user-icon {
      width: 32px;
      height: 32px;
      margin-right: 8px;
      border-radius: 50%;
    }
    .el-dropdown {
      cursor: pointer;
      color: #fff;
    }
  }
}
</style>

```
