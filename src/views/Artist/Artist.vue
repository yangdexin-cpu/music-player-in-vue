<template>
  <div>
    <back-header title="歌手" color="red"/>
    <section class="left-right-padding-box artist-container">
      <section class="category-section" v-if="!selectedCategory">
        <div class="category-item" @click="selectCategory('chinese')">
          <div class="category-icon chinese">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">华语歌手</h3>
        </div>
        <div class="category-item" @click="selectCategory('japanese')">
          <div class="category-icon japanese">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">日本歌手</h3>
        </div>
        <div class="category-item" @click="selectCategory('western')">
          <div class="category-icon western">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">欧美歌手</h3>
        </div>
        <div class="category-item" @click="selectCategory('korean')">
          <div class="category-icon korean">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">韩国歌手</h3>
        </div>
        <div class="category-item" @click="selectCategory('band')">
          <div class="category-icon band">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">乐队组合</h3>
        </div>
        <div class="category-item" @click="selectCategory('classic')">
          <div class="category-icon classic">
            <i class="iconfont icon-user"></i>
          </div>
          <h3 class="category-title">经典老歌</h3>
        </div>
      </section>

      <section class="artist-list-section" v-else-if="!selectedArtist">
        <div class="back-to-category" @click="selectedCategory = null">
          <i class="iconfont icon-flow"></i>
          <span>返回分类</span>
        </div>
        <h2 class="section-title">{{ getCategoryTitle() }}</h2>
        <ul class="artist-list">
          <li
            v-for="(artist, index) in getArtistsByCategory()"
            :key="index"
            class="artist-item"
            @click="selectArtist(artist)"
          >
            <div class="artist-avatar">
              <img :src="artist.avatar" :alt="artist.name" class="avatar-img">
            </div>
            <div class="artist-info">
              <h4 class="artist-name">{{ artist.name }}</h4>
              <p class="artist-desc">{{ artist.description }}</p>
            </div>
            <i class="iconfont icon-flow arrow"></i>
          </li>
        </ul>
      </section>

      <section class="songs-section" v-else>
        <div class="back-to-category" @click="selectedArtist = null">
          <i class="iconfont icon-flow"></i>
          <span>返回歌手列表</span>
        </div>
        <div class="artist-detail-header">
          <div class="artist-avatar-large">
            <img :src="selectedArtist.avatar" :alt="selectedArtist.name" class="avatar-large-img">
          </div>
          <div class="artist-detail-info">
            <h2 class="artist-detail-name">{{ selectedArtist.name }}</h2>
            <p class="artist-detail-desc">{{ selectedArtist.description }}</p>
          </div>
        </div>
        <h3 class="songs-title">热门歌曲</h3>
        <ul class="track-list">
          <li class="track-item" v-for="(item, index) in selectedArtist.songs" :key="index">
            <router-link
              :to="{name: 'Song', query: {name: item.name, singers: item.singers, id:item.id}, params: {coverImgUrl: item.coverImgUrl}}"
              class="link-to-play-control"
            >
              <div class="track-rank">{{index + 1}}</div>
              <div class="track-info">
                <p class="track-title ellipsis">{{item.name}}</p>
                <p class="track-desc ellipsis">{{item.singers}}</p>
              </div>
            </router-link>
          </li>
        </ul>
      </section>
    </section>
  </div>
</template>

<script>
import BackHeader from '../../components/BackHeader.vue';

export default {
  data() {
    return {
      selectedCategory: null,
      selectedArtist: null,
      artists: {
        chinese: [
          {
            name: '周杰伦',
            description: '华语流行音乐天王，创作型歌手、音乐人、演员、导演',
            avatar: 'https://img.zcool.cn/community/01c87a5d1c2f3aa801211f51b7e53e.png',
            songs: [
              {
                name: '晴天', singers: '周杰伦', id: 186016, coverImgUrl: 'https://img.zcool.cn/community/01a07a5d1c2f3aa8012055198a5218.png',
              },
              {
                name: '七里香', singers: '周杰伦', id: 186001, coverImgUrl: 'https://img.zcool.cn/community/01a07a5d1c2f3aa8012055198a5218.png',
              },
              {
                name: '稻香', singers: '周杰伦', id: 185809, coverImgUrl: 'https://img.zcool.cn/community/01a07a5d1c2f3aa8012055198a5218.png',
              },
              {
                name: '青花瓷', singers: '周杰伦', id: 186000, coverImgUrl: 'https://img.zcool.cn/community/01a07a5d1c2f3aa8012055198a5218.png',
              },
              {
                name: '告白气球', singers: '周杰伦', id: 41500004, coverImgUrl: 'https://img.zcool.cn/community/01a07a5d1c2f3aa8012055198a5218.png',
              },
            ],
          },
          {
            name: '林俊杰',
            description: '新加坡华语流行歌手、词曲创作者、音乐制作人',
            avatar: 'https://img.zcool.cn/community/01d07a5d1c2f3aa80120664b3873a7.png',
            songs: [
              {
                name: '江南', singers: '林俊杰', id: 108385, coverImgUrl: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
              },
              {
                name: '曹操', singers: '林俊杰', id: 108388, coverImgUrl: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
              },
              {
                name: '修炼爱情', singers: '林俊杰', id: 25638484, coverImgUrl: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
              },
              {
                name: '可惜没如果', singers: '林俊杰', id: 30431356, coverImgUrl: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
              },
              {
                name: '小酒窝', singers: '林俊杰/蔡卓妍', id: 108390, coverImgUrl: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
              },
            ],
          },
          {
            name: '陈奕迅',
            description: '香港著名歌手，被誉为"歌神"接班人',
            avatar: 'https://img.zcool.cn/community/01e07a5d1c2f3aa8012055197a5225.png',
            songs: [
              {
                name: '十年', singers: '陈奕迅', id: 65538, coverImgUrl: 'https://img.zcool.cn/community/01b07a5d1c2f3aa801211f518f7224.png',
              },
              {
                name: '富士山下', singers: '陈奕迅', id: 65533, coverImgUrl: 'https://img.zcool.cn/community/01b07a5d1c2f3aa801211f518f7224.png',
              },
              {
                name: 'K歌之王', singers: '陈奕迅', id: 65528, coverImgUrl: 'https://img.zcool.cn/community/01b07a5d1c2f3aa801211f518f7224.png',
              },
              {
                name: '浮夸', singers: '陈奕迅', id: 65534, coverImgUrl: 'https://img.zcool.cn/community/01b07a5d1c2f3aa801211f518f7224.png',
              },
              {
                name: '红玫瑰', singers: '陈奕迅', id: 65529, coverImgUrl: 'https://img.zcool.cn/community/01b07a5d1c2f3aa801211f518f7224.png',
              },
            ],
          },
        ],
        japanese: [
          {
            name: '米津玄师',
            description: '日本创作歌手、音乐人、插画师',
            avatar: 'https://img.zcool.cn/community/01f07a5d1c2f3aa801205519880142.png',
            songs: [
              {
                name: 'Lemon', singers: '米津玄师', id: 536596245, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: 'Loser', singers: '米津玄师', id: 424725040, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '打上花火', singers: '米津玄师/DAOKO', id: 493058981, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '马与鹿', singers: '米津玄师', id: 461307165, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: 'Flamingo', singers: '米津玄师', id: 1330348064, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
            ],
          },
          {
            name: '宇多田光',
            description: '日本知名创作歌手、音乐制作人',
            avatar: 'https://img.zcool.cn/community/01007a5d1c2f3aa801211f51a9c515.png',
            songs: [
              {
                name: 'First Love', singers: '宇多田光', id: 602454, coverImgUrl: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
              },
              {
                name: 'Automatic', singers: '宇多田光', id: 602455, coverImgUrl: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
              },
              {
                name: 'Beautiful World', singers: '宇多田光', id: 22865412, coverImgUrl: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
              },
              {
                name: '光', singers: '宇多田光', id: 602456, coverImgUrl: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
              },
              {
                name: 'Prisoner Of Love', singers: '宇多田光', id: 602457, coverImgUrl: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
              },
            ],
          },
        ],
        western: [
          {
            name: 'Taylor Swift',
            description: '美国创作型女歌手、音乐制作人、演员',
            avatar: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
            songs: [
              {
                name: 'Love Story', singers: 'Taylor Swift', id: 4121568, coverImgUrl: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
              },
              {
                name: 'Shake It Off', singers: 'Taylor Swift', id: 29725755, coverImgUrl: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
              },
              {
                name: 'Blank Space', singers: 'Taylor Swift', id: 30431352, coverImgUrl: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
              },
              {
                name: 'Cardigan', singers: 'Taylor Swift', id: 1461707965, coverImgUrl: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
              },
              {
                name: 'Willow', singers: 'Taylor Swift', id: 1497040151, coverImgUrl: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
              },
            ],
          },
          {
            name: 'Ed Sheeran',
            description: '英国创作型男歌手、吉他手',
            avatar: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
            songs: [
              {
                name: 'Shape of You', singers: 'Ed Sheeran', id: 460649735, coverImgUrl: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
              },
              {
                name: 'Perfect', singers: 'Ed Sheeran', id: 505086408, coverImgUrl: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
              },
              {
                name: 'Thinking Out Loud', singers: 'Ed Sheeran', id: 30431353, coverImgUrl: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
              },
              {
                name: 'Photograph', singers: 'Ed Sheeran', id: 30431354, coverImgUrl: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
              },
              {
                name: 'Bad Habits', singers: 'Ed Sheeran', id: 1862195263, coverImgUrl: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
              },
            ],
          },
        ],
        korean: [
          {
            name: 'BTS (防弹少年团)',
            description: '韩国男子演唱组合，全球知名K-Pop团体',
            avatar: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
            songs: [
              {
                name: 'Dynamite', singers: 'BTS', id: 1482865446, coverImgUrl: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
              },
              {
                name: 'Butter', singers: 'BTS', id: 1868355924, coverImgUrl: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
              },
              {
                name: 'Boy With Luv', singers: 'BTS/Halsey', id: 1363948882, coverImgUrl: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
              },
              {
                name: 'Spring Day', singers: 'BTS', id: 461307168, coverImgUrl: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
              },
              {
                name: 'Fake Love', singers: 'BTS', id: 557581288, coverImgUrl: 'https://img.zcool.cn/community/01907a5d1c2f3aa8012055198c5217.png',
              },
            ],
          },
          {
            name: 'IU (李知恩)',
            description: '韩国女歌手、演员、主持人',
            avatar: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
            songs: [
              {
                name: 'Blueming', singers: 'IU', id: 1415331009, coverImgUrl: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
              },
              {
                name: 'Celebrity', singers: 'IU', id: 1817058609, coverImgUrl: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
              },
              {
                name: 'Palette', singers: 'IU/G-DRAGON', id: 494874093, coverImgUrl: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
              },
              {
                name: 'Through the Night', singers: 'IU', id: 461307169, coverImgUrl: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
              },
              {
                name: 'Good Day', singers: 'IU', id: 28059488, coverImgUrl: 'https://img.zcool.cn/community/01207a5d1c2f3aa8012055197d7226.png',
              },
            ],
          },
        ],
        band: [
          {
            name: '五月天',
            description: '台湾著名摇滚乐团，华语乐坛最具影响力的乐队之一',
            avatar: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
            songs: [
              {
                name: '温柔', singers: '五月天', id: 386538, coverImgUrl: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
              },
              {
                name: '倔强', singers: '五月天', id: 386539, coverImgUrl: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
              },
              {
                name: '突然好想你', singers: '五月天', id: 386540, coverImgUrl: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
              },
              {
                name: '干杯', singers: '五月天', id: 28718338, coverImgUrl: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
              },
              {
                name: '后来的我们', singers: '五月天', id: 479385629, coverImgUrl: 'https://img.zcool.cn/community/01807a5d1c2f3aa801211f51d8e51c.png',
              },
            ],
          },
          {
            name: '苏打绿',
            description: '台湾独立乐团，以独特的音乐风格著称',
            avatar: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
            songs: [
              {
                name: '小情歌', singers: '苏打绿', id: 376033, coverImgUrl: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
              },
              {
                name: '无与伦比的美丽', singers: '苏打绿', id: 376034, coverImgUrl: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
              },
              {
                name: '我好想你', singers: '苏打绿', id: 28718340, coverImgUrl: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
              },
              {
                name: '他夏了夏天', singers: '苏打绿', id: 376035, coverImgUrl: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
              },
              {
                name: '再遇见', singers: '苏打绿', id: 28718341, coverImgUrl: 'https://img.zcool.cn/community/01707a5d1c2f3aa801211f51c7e51a.png',
              },
            ],
          },
        ],
        classic: [
          {
            name: '邓丽君',
            description: '华语乐坛传奇天后，永恒的经典',
            avatar: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
            songs: [
              {
                name: '月亮代表我的心', singers: '邓丽君', id: 5258912, coverImgUrl: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
              },
              {
                name: '甜蜜蜜', singers: '邓丽君', id: 5258913, coverImgUrl: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
              },
              {
                name: '夜来香', singers: '邓丽君', id: 5258914, coverImgUrl: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
              },
              {
                name: '小城故事', singers: '邓丽君', id: 5258915, coverImgUrl: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
              },
              {
                name: '我只在乎你', singers: '邓丽君', id: 5258916, coverImgUrl: 'https://img.zcool.cn/community/01407a5d1c2f3aa801205519757221.png',
              },
            ],
          },
          {
            name: '张国荣',
            description: '香港乐坛传奇，永远的哥哥',
            avatar: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
            songs: [
              {
                name: '当年情', singers: '张国荣', id: 191232, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '沉默是金', singers: '张国荣', id: 191233, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '风继续吹', singers: '张国荣', id: 191234, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '倩女幽魂', singers: '张国荣', id: 191235, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
              {
                name: '我', singers: '张国荣', id: 191236, coverImgUrl: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
              },
            ],
          },
        ],
      },
    };
  },
  components: {
    BackHeader,
  },
  methods: {
    selectCategory(category) {
      this.selectedCategory = category;
    },
    selectArtist(artist) {
      this.selectedArtist = artist;
    },
    getCategoryTitle() {
      const titles = {
        chinese: '华语歌手',
        japanese: '日本歌手',
        western: '欧美歌手',
        korean: '韩国歌手',
        band: '乐队组合',
        classic: '经典老歌',
      };
      return titles[this.selectedCategory] || '';
    },
    getArtistsByCategory() {
      return this.artists[this.selectedCategory] || [];
    },
  },
};
</script>

<style scoped lang="less">
.artist-container {
  padding-top: 0.54rem;
}

.category-section {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  margin-top: 0.15rem;

  .category-item {
    width: 32%;
    text-align: center;
    padding: 0.2rem 0;
    background: #fff;
    border-radius: 0.08rem;
    box-shadow: 0 0.02rem 0.1rem rgba(0, 0, 0, 0.08);
    margin-bottom: 0.12rem;

    .category-icon {
      width: 0.6rem;
      height: 0.6rem;
      border-radius: 50%;
      margin: 0 auto 0.1rem;
      display: flex;
      align-items: center;
      justify-content: center;

      i {
        font-size: 0.28rem;
        color: #fff;
      }

      &.chinese {
        background: linear-gradient(135deg, #d44439 0%, #ff6b6b 100%);
      }

      &.japanese {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      }

      &.western {
        background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
      }

      &.korean {
        background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
      }

      &.band {
        background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
      }

      &.classic {
        background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
      }
    }

    .category-title {
      font-size: 0.14rem;
      color: #333;
      font-weight: 500;
    }
  }
}

.artist-list-section {
  margin-top: 0.15rem;

  .back-to-category {
    display: flex;
    align-items: center;
    padding: 0.1rem 0;
    margin-bottom: 0.1rem;
    font-size: 0.14rem;
    color: #d44439;

    i {
      font-size: 0.16rem;
      margin-right: 0.05rem;
    }
  }

  .section-title {
    font-size: 0.18rem;
    font-weight: 500;
    margin-bottom: 0.15rem;
    color: #333;
  }

  .artist-list {
    .artist-item {
      display: flex;
      align-items: center;
      background: #fff;
      border-radius: 0.08rem;
      padding: 0.12rem;
      margin-bottom: 0.12rem;
      box-shadow: 0 0.01rem 0.08rem rgba(0, 0, 0, 0.06);

      .artist-avatar {
        width: 0.5rem;
        height: 0.5rem;
        border-radius: 50%;
        overflow: hidden;
        flex-shrink: 0;
        margin-right: 0.12rem;

        .avatar-img {
          width: 100%;
          height: 100%;
          object-fit: cover;
        }
      }

      .artist-info {
        flex: 1;

        .artist-name {
          font-size: 0.16rem;
          font-weight: 500;
          color: #333;
          margin-bottom: 0.03rem;
        }

        .artist-desc {
          font-size: 0.12rem;
          color: #999;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
        }
      }

      .arrow {
        font-size: 0.16rem;
        color: #ccc;
        flex-shrink: 0;
      }
    }
  }
}

.songs-section {
  margin-top: 0.15rem;

  .back-to-category {
    display: flex;
    align-items: center;
    padding: 0.1rem 0;
    margin-bottom: 0.1rem;
    font-size: 0.14rem;
    color: #d44439;

    i {
      font-size: 0.16rem;
      margin-right: 0.05rem;
    }
  }

  .artist-detail-header {
    display: flex;
    align-items: center;
    background: #fff;
    border-radius: 0.08rem;
    padding: 0.15rem;
    margin-bottom: 0.15rem;
    box-shadow: 0 0.01rem 0.08rem rgba(0, 0, 0, 0.06);

    .artist-avatar-large {
      width: 0.8rem;
      height: 0.8rem;
      border-radius: 50%;
      overflow: hidden;
      flex-shrink: 0;
      margin-right: 0.15rem;

      .avatar-large-img {
        width: 100%;
        height: 100%;
        object-fit: cover;
      }
    }

    .artist-detail-info {
      flex: 1;

      .artist-detail-name {
        font-size: 0.18rem;
        font-weight: 600;
        color: #333;
        margin-bottom: 0.05rem;
      }

      .artist-detail-desc {
        font-size: 0.12rem;
        color: #999;
        line-height: 1.5;
      }
    }
  }

  .songs-title {
    font-size: 0.16rem;
    font-weight: 500;
    margin-bottom: 0.1rem;
    color: #333;
    padding-left: 0.05rem;
    border-left: 0.04rem solid #d44439;
  }

  .track-list {
    margin-bottom: 1rem;
    .track-item {
      .link-to-play-control {
        display: flex;
        align-items: center;
        height: 0.6rem;
        border-bottom: 1px solid #e4e4e4;
        background: #fff;
        padding: 0 0.05rem;
        margin-bottom: 0.02rem;
        border-radius: 0.04rem;
        .track-rank {
          text-align: center;
          width: 16%;
          font-size: 0.18rem;
          color: #d44439;
          font-weight: 500;
        }
        .track-info {
          width: 84%;
          .track-title {
            font-size: 0.16rem;
          }
          .track-desc {
            font-size: 0.14rem;
            color: #757575;
          }
        }
      }
    }
  }
}
</style>
