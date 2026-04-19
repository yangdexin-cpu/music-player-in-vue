<template>
  <section class="login-wrap">
    <back-header title="手机号登录" color="red"></back-header>
    <form action @submit="tryToLogin">
      <div class="phone-number-container">
        <label>
          <i class="iconfont icon-shouji"></i>
          <span class="country-code">+86</span>
        </label>
        <input
          class="tel-input"
          type="tel"
          autofocus
          v-model="tel"
          required
          pattern="^1[34578]\d{9}"
        >
        <button class="clean-btn" @click="cleanTel">
          <i class="iconfont icon-chahao"></i>
        </button>
      </div>
      <div class="password-container">
        <label for>
          <i class="iconfont icon-suo"></i>
        </label>
        <input
          class="password-input"
          type="password"
          placeholder="请输入密码"
          v-model="password"
          required
        >
      </div>
      <div class="login-btn-container">
        <input class="login-btn" type="submit" value="登录">
      </div>
      <div class="register-link-container">
        <span class="register-link" @click="goToRegister">没有账户？去注册</span>
      </div>
    </form>
    <reminder :word="reminderWord" :ifShow="reminderFlag" :callback="resetReminder"></reminder>
  </section>
</template>

<script>
import { mapActions } from 'vuex';
import BackHeader from '../../components/BackHeader.vue';
import Reminder from '../../components/Reminder.vue';
import { login } from '../../api/Login';

export default {
  name: 'Login',
  data() {
    return {
      tel: null,
      password: null,
      reminderFlag: false,
      reminderWord: '',
    };
  },
  methods: {
    ...mapActions(['getThenSetLoginStatus']),
    cleanTel() {
      this.tel = null;
    },
    goToRegister() {
      this.$router.replace('/register');
    },
    resetReminder() {
      this.reminderFlag = false;
    },
    async tryToLogin(e) {
      e.preventDefault();

      if (!this.tel || this.tel.length !== 11) {
        this.reminderFlag = true;
        this.reminderWord = '请输入11位有效手机号';
        return;
      }

      if (!this.password) {
        this.reminderFlag = true;
        this.reminderWord = '请输入密码';
        return;
      }

      const users = JSON.parse(localStorage.getItem('users') || '[]');
      const user = users.find(u => u.tel === this.tel);

      if (!user) {
        this.reminderFlag = true;
        this.reminderWord = '账号错误，请检查手机号是否正确';
        return;
      }

      if (user.password !== this.password) {
        this.reminderFlag = true;
        this.reminderWord = '密码错误，请重新输入';
        return;
      }

      localStorage.setItem('uid', user.id);
      localStorage.setItem('currentUser', JSON.stringify(user));

      try {
        const res = await login(this.tel, this.password);
        localStorage.setItem('uid', res.account.id);
        await this.getThenSetLoginStatus();
      } catch (error) {
        console.log('后端登录失败，使用本地模拟登录');
        this.$store.commit('UPDATE_LOGIN_STATUS', true);
      }

      this.reminderFlag = true;
      this.reminderWord = '登录成功！';

      setTimeout(() => {
        this.$router.replace('/my');
      }, 1000);
    },
  },
  components: {
    BackHeader,
    Reminder,
  },
};
</script>

<style scoped lang='less'>
.login-wrap {
  padding-top: 0.44rem;
  .phone-number-container,
  .password-container {
    position: relative;
    border-bottom: 1px solid #e4e4e4;
    padding: 0.05rem 0;
    margin: 0.2rem 0.2rem;
  }
  .tel-input,
  .password-input {
    font-size: 16px;
    margin-left: 0.1rem;
    border: none;
  }
  .iconfont {
    font-size: 18px;
    color: gray;
  }
  .country-code {
    font-size: 16px;
    margin: 0 0.1rem;
  }
  .clean-btn {
    position: absolute;
    right: .05rem;
  }
  .login-btn-container {
    text-align: center;
    .login-btn {
      background: #d44439;
      color: #f1f1f1;
      border: none;
      width: 90%;
      height: 0.4rem;
      border-radius: 0.2rem;
      font-size: 16px;
    }
  }
  .register-link-container {
    text-align: center;
    margin-top: 0.2rem;
    .register-link {
      color: #d44439;
      font-size: 14px;
      text-decoration: underline;
      cursor: pointer;
    }
  }
}
</style>
