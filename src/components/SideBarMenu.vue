<template>
  <section class="side-bar-menu">
    <div class="menu-top">
      <div class="unlogin-style" v-if="!loginStatus">
        <p class="login-desc1">音乐给我力量</p>
        <p class="login-desc2">Music give me power!</p>
        <div class="login-btn-container">
          <button class="login-btn" @click="toLoginPage">立即登录</button>
        </div>
      </div>
      <div class="haslogin-style" v-else>
        <div class="img-container">
          <img v-lazy="avatarUrl" alt class="avatar">
        </div>
        <h1 class="nickname">{{nickname}}</h1>
      </div>
    </div>
    <div class="menu-body">
      <ul class="menu-list">
        <li class="menu-item" @click="handleMenuItem('setting')">
          <i class="iconfont icon-suo"></i>
          <span class="menu-text">设置</span>
          <i class="iconfont icon-flow arrow"></i>
        </li>
        <li class="menu-item" @click="handleMenuItem('clean')">
          <i class="iconfont icon-chahao"></i>
          <span class="menu-text">清理占用空间</span>
          <i class="iconfont icon-flow arrow"></i>
        </li>
        <li class="menu-item" @click="handleMenuItem('minor')">
          <i class="iconfont icon-yinyue"></i>
          <span class="menu-text">未成年人模式</span>
          <i class="iconfont icon-flow arrow"></i>
        </li>
        <li class="menu-item" @click="handleMenuItem('ringtone')">
          <i class="iconfont icon-erji"></i>
          <span class="menu-text">铃声专区</span>
          <i class="iconfont icon-flow arrow"></i>
        </li>
        <li class="menu-item" @click="handleMenuItem('timer')">
          <i class="iconfont icon-rili"></i>
          <span class="menu-text">定时关闭</span>
          <i class="iconfont icon-flow arrow"></i>
        </li>
        <template v-if="loginStatus">
          <li class="menu-item" @click="handleMenuItem('dress')">
            <i class="iconfont icon-aixin"></i>
            <span class="menu-text">装扮中心</span>
            <i class="iconfont icon-flow arrow"></i>
          </li>
          <li class="menu-item" @click="handleMenuItem('creator')">
            <i class="iconfont icon-icon--"></i>
            <span class="menu-text">创作者中心</span>
            <i class="iconfont icon-flow arrow"></i>
          </li>
          <li class="menu-item" @click="handleMenuItem('security')">
            <i class="iconfont icon-suo"></i>
            <span class="menu-text">安全中心</span>
            <i class="iconfont icon-flow arrow"></i>
          </li>
          <li class="menu-item" @click="handleMenuItem('logout')">
            <i class="iconfont icon-guanji"></i>
            <span class="menu-text">注销账号</span>
            <i class="iconfont icon-flow arrow"></i>
          </li>
        </template>
      </ul>
    </div>
    <div class="menu-footer" v-if="loginStatus">
      <div class="btn-wrap">
        <button class="logout-btn" @click="logoutThenUpdateLoginStatus">
          <i class="iconfont icon-guanji"></i>
          退出登录
        </button>
      </div>
    </div>
  </section>
</template>

<script>
import { mapGetters, mapActions } from 'vuex';

import { logout, getUserDetail } from '../api/SideBar';

export default {
  props: ['children'],
  data() {
    return {
      nickname: null,
      avatarUrl: null,
    };
  },
  computed: {
    ...mapGetters(['loginStatus']),
  },
  watch: {
    async loginStatus(hasLogined) {
      if (hasLogined) {
        try {
          const res = await getUserDetail(localStorage.getItem('uid'));
          this.nickname = res.profile.nickname;
          this.avatarUrl = res.profile.avatarUrl;
        } catch (error) {
          console.log(error);
        }
      }
    },
  },
  methods: {
    ...mapActions(['getThenSetLoginStatus']),
    async logoutThenUpdateLoginStatus() {
      try {
        await logout();
        localStorage.removeItem('uid');
        localStorage.removeItem('currentUser');
        this.getThenSetLoginStatus();
      } catch (error) {
        console.log(error);
      }
    },
    toLoginPage() {
      this.$props.children[1].slideout.close();
      this.$router.push('/login');
    },
    handleMenuItem(type) {
      switch (type) {
        case 'setting':
          console.log('点击了设置');
          break;
        case 'clean':
          console.log('点击了清理占用空间');
          break;
        case 'minor':
          console.log('点击了未成年人模式');
          break;
        case 'ringtone':
          console.log('点击了铃声专区');
          break;
        case 'timer':
          console.log('点击了定时关闭');
          break;
        case 'dress':
          console.log('点击了装扮中心');
          break;
        case 'creator':
          console.log('点击了创作者中心');
          break;
        case 'security':
          console.log('点击了安全中心');
          break;
        case 'logout':
          console.log('点击了注销账号');
          break;
        default:
          break;
      }
    },
  },
};
</script>

<style scoped lang='less'>
.side-bar-menu {
  position: relative;
  height: 100vh;
  background: #fff;
  .menu-top {
    height: 1.7rem;
    padding-top: 0.4rem;
    background: #000;
    .login-desc1,
    .login-desc2 {
      color: lightgray;
      text-align: center;
      padding-bottom: 0.02rem;
    }
    .login-btn-container {
      padding-top: 0.1rem;
      text-align: center;
      .login-btn {
        border: 1px solid lightgray;
        padding: 0.05rem 0.35rem;
        border-radius: 0.14rem;
        background: #000;
        color: #f1f1f1;
      }
    }

    .haslogin-style {
      .img-container {
        text-align: center;
        .avatar {
          width: 0.7rem;
          height: 0.7rem;
          border-radius: 50%;
        }
      }
      .nickname {
        font-weight: 400;
        font-size: 18px;
        text-align: center;
        color: #fff;
      }
    }
  }
  .menu-body {
    background: #fff;
    overflow-y: auto;
    padding-bottom: 0.6rem;
  }
  .menu-list {
    padding: 0.1rem 0;
    .menu-item {
      display: flex;
      align-items: center;
      padding: 0.15rem 0.2rem;
      color: #333;
      font-size: 0.15rem;
      border-bottom: 1px solid #f0f0f0;
      &:active {
        background: #f5f5f5;
      }
      .iconfont {
        font-size: 0.2rem;
        color: #d44439;
      }
      .menu-text {
        flex: 1;
        margin-left: 0.15rem;
      }
      .arrow {
        font-size: 0.14rem;
        color: #ccc;
        transform: rotate(270deg);
      }
    }
  }
  .menu-footer {
    position: fixed;
    width: 85%;
    bottom: 0;
    padding: 0.1rem;
    border-top: 1px solid #e4e4e4;
    background: #fff;
    .btn-wrap {
      display: flex;
      justify-content: space-around;
      .logout-btn,
      .iconfont {
        font-size: 16px;
        font-weight: 300;
        color: #d44439;
      }
      .logout-btn {
        padding: 0.1rem 0.3rem;
        border-radius: 0.04rem;
      }
    }
  }
}
</style>
