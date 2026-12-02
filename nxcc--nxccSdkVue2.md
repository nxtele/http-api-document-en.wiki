# NXCloud Call Center SDK Component Integration Guide（vue2）

#### 1. Installation (npm)

`npm install nx-cc-vue2`

Tip: Restart the project after each installation or update.

#### 2. Import the component and language packs (Vue 2)

##### main.js

```
import nxcc from 'nx-cc-vue2/nx-cc-vue2.common'
import 'nx-cc-vue2/nx-cc-vue2.css'
// Chinese and English language packs
import Cookies from "js-cookie";
import VueI18n from 'vue-i18n'
import zh from 'nx-cc-vue2/nx-cc-vue2-zh.js'
import en from 'nx-cc-vue2/nx-cc-vue2-en.js'
Vue.use(nxcc)
// Register i18n
Vue.use(VueI18n)
// Import the language packs in the appropriate file for your project
const messages = {
  zh: {
    ...zh
  },
  en: {
    ...en
  },
};
const language = (navigator.language || 'zh').toLocaleLowerCase(); // Get the browser language
const i18n = new VueI18n({
  locale: Cookies.get("locale") == "en-US" ? 'en' : 'zh' || language.split('-')[0] || 'zh',
  fallbackLocale: 'zh', // Set the fallback language
  globalInjection: true,
  legacy: false,
  messages,
})
new Vue({
  i18n,
  render: h => h(App)
}).$mount('#app')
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
   ```

2. Get the CAPTCHA image and key

   ```
   this.$refs.nxcc.getVerifys((res) => {
       this.imgs = res.image; // CAPTCHA image
       this.form.key = res.key; // CAPTCHA image key
   });
   ```

3. Enter the username, password, and CAPTCHA from the returned image on the custom login page, then sign in

   ```
   const loginInfo = {
       graphVerificationCode: 'CAPTCHA',
       key: 'CAPTCHA image key',
       email: 'Username',
       password: 'Password',
   }
   this.$refs.nxcc.loginSaas(loginInfo);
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

 loginOk(obj) {
    console.log(obj.onRegistered) // obj.onRegistered is true when registration succeeds
};
```

#### 5. Softphone status

```
<nx-dial ref="nxcc" @dialStatus="dialStatus"></nx-dial>

dialStatus(obj){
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

this.$refs.nxcc.loginOuts();
```

#### 7. Check whether the token expired or an agent is assigned

```
<nx-dial ref="nxcc" @isLogin="isLogin"></nx-dial>

isLogin(obj) {
  console.log(obj.islogin) // obj.islogin is false when the token has expired
  console.log(obj.isHaveSeat) // obj.isHaveSeat is false when no agent is assigned
};
```

#### 8. Set dial pad visibility and prefill the number

```
<nx-dial ref="nxcc" :paramOptions="paramOptions"></nx-dial>

const paramOptions = {
 visible: false, // Control dial pad visibility
 callee: "", // Destination number passed to the dial pad
 countryCode: "852", // Country code passed to the dial pad
 hideDialPad: true, // Control dial pad visibility; true: show, false: hide
 hideCallLog: true, // Control recent calls; true: show, false: hide
 hideTips: false, // Hide registration and reconnect prompts; true: hide, false: show
};
```

#### 8. Dial directly from a custom button

Get the caller number list

```
this.$refs.nxcc.getDidExternals((res) => {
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
  <div class="hello">
    <nx-dial
      ref="nxcc"
      @isLogin="isLogin"
      @loginOk="loginOk"
      :paramOptions="paramOptions"
    ></nx-dial>
    <div style="text-align: left">
      <el-button type="primary" @click="loginNxcc">Log in</el-button>
      <el-button type="primary" @click="loginOut">Log out</el-button>
      <el-button type="primary" @click="toCall">Dial directly</el-button>
    </div>
    <el-dialog title="Notice" :visible.sync="dialogVisible" width="30%">
      <el-form ref="form" :model="form" label-width="80px">
        <el-form-item label="Account">
          <el-input v-model="form.email"></el-input>
        </el-form-item>
        <el-form-item label="Password">
          <el-input v-model="form.password"></el-input>
        </el-form-item>
        <el-form-item label="CAPTCHA">
          <el-input v-model="form.graphVerificationCode"></el-input>
          <img :src="imgs" alt="" />
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false">Cancel</el-button>
        <el-button type="primary" @click="testLogin">Confirm</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
export default {
  data() {
    return {
      paramOptions: {},
      dialogVisible: false,
      form: {
        graphVerificationCode: null,
        key: null,
        email: "",
        password: "",
      },
      imgs: null,
    };
  },
  mounted() {
    this.paramOptions = {
    	visible: false, // Control dial pad visibility
 		callee: "", // Destination number passed to the dial pad
 		countryCode: "852", // Country code passed to the dial pad
 		hideDialPad: true, // Control dial pad visibility
 		hideCallLog: true, // Control recent-call component visibility
    };
  },
  methods: {
    isLogin(obj) {
      console.log("Logged out", obj.islogin);
    },

    loginOk(obj) {
      console.log("Registered", obj.onRegistered);
      if (obj.onRegistered == true) {
        this.dialogVisible = false;
      }
    },
    getVerify() {
      this.$refs.nxcc.getVerifys((res) => {
        this.imgs = res.image;
        this.form.key = res.key;
      });
    },
    loginNxcc() {
      this.dialogVisible = true;
      this.getVerify();
    },
    testLogin() {
      let postForm = {
        graphVerificationCode: this.form.graphVerificationCode,
        key: this.form.key,
        email: this.form.email,
        password: this.form.password,
      };
      this.$refs.nxcc.loginSaas(postForm);
    },
    loginOut() {
      this.$refs.nxcc.loginOuts();
    },
    toCall() {
      let numberOptions = {
        caller: '', // Caller number; leave empty to use a random number
  		callee: "85282123931868", // Destination number including country code, for example Hong Kong：852******
  		countryCode: "852", // Destination country code
  		orderId: "66493f1afaa3",  // Optional custom orderId
      };
      this.$refs.nxcc.getNumToCall(numberOptions);
    },
  },
};
</script>

<style scoped lang="scss">
.about {
  width: 100%;
  height: 56px;
  background-color: #333333;
}
</style>

```
