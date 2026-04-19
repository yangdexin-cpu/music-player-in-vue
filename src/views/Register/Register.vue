<template>
  <section class="register-wrap">
    <back-header title="手机号注册" color="red"></back-header>
    <form action @submit="tryToRegister">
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
          placeholder="请输入11位手机号"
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
      <div class="register-btn-container">
        <input class="register-btn" type="submit" value="注册">
      </div>
      <div class="login-link-container">
        <span class="login-link" @click="goToLogin">已有账户？去登录</span>
      </div>
    </form>
    <reminder :word="reminderWord" :ifShow="reminderFlag" :callback="resetReminder"></reminder>
  </section>
</template>

<script>
import BackHeader from '../../components/BackHeader.vue';
import Reminder from '../../components/Reminder.vue';

export default {
  name: 'Register',
  data() {
    return {
      tel: null,
      password: null,
      reminderFlag: false,
      reminderWord: '',
    };
  },
  methods: {
    cleanTel() {
      this.tel = null;
    },
    goToLogin() {
      this.$router.replace('/login');
    },
    resetReminder() {
      this.reminderFlag = false;
    },
    tryToRegister(e) {
      e.preventDefault();

      if (!this.tel || this.tel.length !== 11) {
        this.reminderFlag = true;
        this.reminderWord = '请输入11位有效手机号';
        return;
      }

      if (!this.password || this.password.length < 6) {
        this.reminderFlag = true;
        this.reminderWord = '密码长度至少6位';
        return;
      }

      const telRegex = /^1[34578]\d{9}$/;
      if (!telRegex.test(this.tel)) {
        this.reminderFlag = true;
        this.reminderWord = '请输入有效的手机号';
        return;
      }

      const users = JSON.parse(localStorage.getItem('users') || '[]');
      const existUser = users.find(u => u.tel === this.tel);

      if (existUser) {
        this.reminderFlag = true;
        this.reminderWord = '该手机号已注册，请直接登录';
        return;
      }

      const newUser = {
        id: Date.now().toString(),
        tel: this.tel,
        password: this.password,
        name: `用户${this.tel.slice(-4)}`,
        vipLevel: '普通会员',
        avatar: '',
        recentPlaylist: [],
        selfPlaylists: [
          {
            id: 'self1', name: '我喜欢的音乐', cover: '', count: 0,
          },
          {
            id: 'self2', name: '我的歌单', cover: '', count: 0,
          },
        ],
        collectPlaylists: [
          {
            id: 'collect1', name: '华语精选', cover: '', count: 0,
          },
          {
            id: 'collect2', name: '经典老歌', cover: '', count: 0,
          },
        ],
      };

      users.push(newUser);
      localStorage.setItem('users', JSON.stringify(users));

      this.reminderFlag = true;
      this.reminderWord = '注册成功！即将跳转到登录页面';

      setTimeout(() => {
        this.$router.replace('/login');
      }, 1500);
    },
  },
  components: {
    BackHeader,
    Reminder,
  },
};
</script>

<style scoped lang='less'>
.register-wrap {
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
  .register-btn-container {
    text-align: center;
    .register-btn {
      background: #d44439;
      color: #f1f1f1;
      border: none;
      width: 90%;
      height: 0.4rem;
      border-radius: 0.2rem;
      font-size: 16px;
    }
  }
  .login-link-container {
    text-align: center;
    margin-top: 0.2rem;
    .login-link {
      color: #d44439;
      font-size: 14px;
      text-decoration: underline;
      cursor: pointer;
    }
  }
}
</style>
