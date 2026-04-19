<template>
  <div class="my-container">
    <div class="user-info-section">
      <div class="user-avatar">
        <i class="iconfont icon-yonghu"></i>
      </div>
      <div class="user-details">
        <div class="user-name">{{ currentUser.name || '用户' }}</div>
        <div class="user-vip">
          <span class="vip-badge">{{ currentUser.vipLevel || '普通会员' }}</span>
        </div>
      </div>
    </div>

    <div class="section-title">最近播放</div>
    <ul class="play-list-group">
      <li class="play-list-item">
        <router-link :to="{name: 'RecentPlay'}">
          <div class="icon-container">
            <i class="iconfont icon-bofang1"></i>
          </div>
          <div class="play-list-desc">
            <span class="play-list-title">最近播放</span>
            <span class="play-list-count">（{{recentPlayCount}}）</span>
          </div>
          <div class="arrow-container">
            <i class="iconfont icon-jiantou"></i>
          </div>
        </router-link>
      </li>
    </ul>

    <div class="section-title">自建歌单</div>
    <ul class="playlist-group">
      <li
        v-for="playlist in selfPlaylists"
        :key="playlist.id"
        class="playlist-item"
      >
        <div class="playlist-cover">
          <i class="iconfont icon-gedan"></i>
        </div>
        <div class="playlist-info">
          <div class="playlist-name">{{ playlist.name }}</div>
          <div class="playlist-count">{{ playlist.count }}首</div>
        </div>
        <div class="arrow-container">
          <i class="iconfont icon-jiantou"></i>
        </div>
      </li>
    </ul>

    <div class="section-title">收藏歌单</div>
    <ul class="playlist-group">
      <li
        v-for="playlist in collectPlaylists"
        :key="playlist.id"
        class="playlist-item"
      >
        <div class="playlist-cover">
          <i class="iconfont icon-shoucang"></i>
        </div>
        <div class="playlist-info">
          <div class="playlist-name">{{ playlist.name }}</div>
          <div class="playlist-count">{{ playlist.count }}首</div>
        </div>
        <div class="arrow-container">
          <i class="iconfont icon-jiantou"></i>
        </div>
      </li>
    </ul>
  </div>
</template>

<script>
import { mapActions, mapGetters } from 'vuex';
import { getUserPlaylist } from '../../api/My';

export default {
  name: 'My',
  data() {
    return {
      likelistId: null,
      currentUser: {
        name: '用户',
        vipLevel: '普通会员',
      },
      selfPlaylists: [
        { id: 'self1', name: '我喜欢的音乐', count: 0 },
        { id: 'self2', name: '我的歌单', count: 0 },
      ],
      collectPlaylists: [
        { id: 'collect1', name: '华语精选', count: 50 },
        { id: 'collect2', name: '经典老歌', count: 30 },
        { id: 'collect3', name: '热门榜单', count: 100 },
      ],
    };
  },
  computed: {
    ...mapGetters(['likelistCount', 'recentPlaylist']),
    recentPlayCount() {
      return this.recentPlaylist.length;
    },
  },
  methods: {
    ...mapActions(['getThenSetLikelist']),
    async getData() {
      const uid = localStorage.getItem('uid');
      const userData = localStorage.getItem('currentUser');

      if (userData) {
        try {
          const user = JSON.parse(userData);
          this.currentUser.name = user.name || '用户';
          this.currentUser.vipLevel = user.vipLevel || '普通会员';
        } catch (e) {
          console.log(e);
        }
      }

      try {
        this.getThenSetLikelist(uid);
        this.getLikelistId(uid);
      } catch (error) {
        console.log(error);
      }
    },
    async getLikelistId(uid) {
      try {
        const resUserPlaylist = await getUserPlaylist(uid);
        this.likelistId = resUserPlaylist.playlist[0].id;
      } catch (error) {
        console.log(error);
      }
    },
  },
  created() {
    this.getData();
  },
};
</script>

<style scoped lang='less'>
.my-container {
  padding-bottom: 0.6rem;
}

.user-info-section {
  display: flex;
  align-items: center;
  padding: 0.2rem;
  background: linear-gradient(135deg, #d44439 0%, #ff6b6b 100%);

  .user-avatar {
    width: 0.6rem;
    height: 0.6rem;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.3);
    display: flex;
    align-items: center;
    justify-content: center;

    .iconfont {
      font-size: 0.35rem;
      color: #fff;
    }
  }

  .user-details {
    margin-left: 0.15rem;

    .user-name {
      font-size: 0.18rem;
      color: #fff;
      font-weight: bold;
      margin-bottom: 0.05rem;
    }

    .user-vip {
      .vip-badge {
        display: inline-block;
        padding: 0.02rem 0.08rem;
        background: #ffd700;
        color: #d44439;
        font-size: 0.12rem;
        border-radius: 0.02rem;
        font-weight: bold;
      }
    }
  }
}

.section-title {
  font-size: 0.16rem;
  font-weight: bold;
  color: #333;
  padding: 0.15rem 0.1rem;
  background: #f5f5f5;
}

.play-list-group {
  background: #fff;

  .play-list-item {
    padding: 0.12rem 0.1rem;
    border-bottom: 1px solid #e4e4e4;
    font-size: 0.16rem;

    a {
      display: flex;
      align-items: center;
      text-decoration: none;
      color: inherit;
    }

    .icon-container {
      box-sizing: border-box;
      display: inline-block;
      width: 10%;

      .iconfont {
        font-size: 0.22rem;
        color: #d44439;
        vertical-align: middle;
      }
    }

    .play-list-desc {
      box-sizing: border-box;
      display: inline-block;
      width: 80%;

      > span {
        vertical-align: middle;
      }

      .play-list-title {
        color: #333;
      }

      .play-list-count {
        color: #999;
        font-size: 0.14rem;
        margin-left: 0.05rem;
      }
    }

    .arrow-container {
      width: 10%;
      text-align: right;

      .iconfont {
        font-size: 0.16rem;
        color: #ccc;
      }
    }
  }
}

.playlist-group {
  background: #fff;

  .playlist-item {
    display: flex;
    align-items: center;
    padding: 0.12rem 0.1rem;
    border-bottom: 1px solid #e4e4e4;

    .playlist-cover {
      width: 0.5rem;
      height: 0.5rem;
      background: #f5f5f5;
      border-radius: 0.04rem;
      display: flex;
      align-items: center;
      justify-content: center;

      .iconfont {
        font-size: 0.25rem;
        color: #d44439;
      }
    }

    .playlist-info {
      flex: 1;
      margin-left: 0.12rem;

      .playlist-name {
        font-size: 0.16rem;
        color: #333;
        margin-bottom: 0.04rem;
      }

      .playlist-count {
        font-size: 0.13rem;
        color: #999;
      }
    }

    .arrow-container {
      .iconfont {
        font-size: 0.16rem;
        color: #ccc;
      }
    }
  }
}
</style>
