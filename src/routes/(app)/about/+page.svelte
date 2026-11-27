<script lang="ts">
  import BandMember from "$src/components/BandMember.svelte";
  import IrBanner from "$assets/ir-banner.png?enhanced";
</script>

<svelte:head>
  <title>Weird Phishes | About</title>
</svelte:head>

<div class="space-y-4 md:space-y-4 mt-6">
  <enhanced:img alt="In Rainbows Banner" src={IrBanner} />
  <div class="w-full h-0.25 bg-gray-200"></div>
  <p class="italic font-medium text-lg">
    "While the hybrid cover band thing has been done before, the way Weird
    Phishes combines their two sources of inspiration is both imaginative and
    principled."&nbsp;&nbsp;-<a
      class="link"
      href="https://liveforlivemusic.com/news/weird-phishes-video/"
      target="blank">Live for Live Music</a
    >
  </p>
  <div class="w-full h-0.25 bg-gray-200"></div>

  <div class="bg-phish-purple w-full h-1"></div>
  <span class="text-sm uppercase font-light tracking-wider">About the Band</span
  >
  <div class="bg-white w-full border-1 shadow-sm p-2.5 flex flex-col space-y-2">
    <p class="bio-text">
      Weird Phishes mashes up Radiohead and Phish to deliver an inventive live
      music experience like no other. With full-album performances, unexpected
      mashups, and gluey funk-driven improvisation, their jam-heavy take on
      alt-rock classics has sparked an unexpected energy in audiences across the
      northeast. Cleverly avoiding the "tribute" trope, Weird Phishes injects
      completely new emotion in familiar material by merging the iconic
      melancholy rock of Radiohead with the spirit, humor, and improvisational
      nature of Phish.
    </p>
    <p class="bio-text">
      The band has earned praise from Live for Live Music, who called their
      performance a “highlight reel of tension-and-release and upending
      expectations,” while fans rave about the performances online. “Bought
      tickets on a whim because I love both bands, had wanted to check out the
      club, and thought it would be amusing. I was not expecting such incredible
      musicianship and thought that had gone into their set...it was one of the
      best shows I’ve seen in years.” Said one user. “Clean, creative mashups of
      a favorite album and great Phish selections. Great energy.” says another.
      “Impossibly excellent show.”
    </p>
    <p class="bio-text">
      Formed in 2019, Weird Phishes quickly solidified their place in the New
      England jam community. In addition to multiple headlining performances at
      jam-staple venues like Nectar’s, Brooklyn Bowl, Park City Music Hall, and
      Paradise Rock Club, they’ve also hosted a wealth of Phish afterparties,
      including back-to-back Fenway nights in both 2019 and 2026 and a
      performance at NYC’s Sony Hall.
    </p>
    <p class="bio-text">
      The band has been busy couple of years, span from career-spanning freeform
      mashup shows to full-album deep dives, reimagining classics like “Ok
      Computer,” “Kid A,” and “In Rainbows,” and in true Phish fashion, no two
      setlists have ever matched. Live For Live Music may have said it best -
      “While the hybrid cover band thing has been done before, the way Weird
      Phishes combines their two sources of inspiration is both imaginative and
      principled.”
    </p>
  </div>

  <div class="bg-phish-purple w-full h-1"></div>
  <span class="text-sm uppercase font-light tracking-wider"
    >Weird Phishes Is</span
  >
  <div class="bg-white w-full border-1 shadow-sm p-2.5 flex flex-col">
    <div class="space-y-8 md:space-y-4">
      <div
        class="flex justify-around items-start space-x-4 flex-col items-center space-y-8 md:flex-row md:space-y-0"
      >
        <BandMember
          name="Alex Glover"
          instrument="Guitar/Vocals"
          img="https://www.dropbox.com/s/t09i0ghyg0endaq/alex.jpg?raw=1"
          description={`Alex Glover is a multi-instrumentalist and producer living in Boston, MA. He is a member of post-rock group It Was A Good Dream and releases experimental electronic music through his Ellimist moniker. In 2021 he was named "Producer of the Year" at the New England Music Awards.`}
        />
        <BandMember
          name="Josh Knowles"
          instrument="Violin/Vocals"
          img="https://www.dropbox.com/s/krbh2m2poret6qw/josh.jpg?raw=1"
          description="Josh Knowles is an electric violinist, singer/songwriter, and composer. He has featured on albums by The Front Bottoms, Taking Back Sunday, and An Horse, performed on stages for Barack Obama, David Letterman and James Taylor, and frequently collaborates with Cirio Collective and Boston Ballet"
        />
      </div>
      <div
        class="flex justify-around items-start space-x-4 flex-col items-center space-y-8 md:flex-row md:space-y-0"
      >
        <BandMember
          name="Jordan Fairless"
          instrument="Bass Guitar"
          img="https://www.dropbox.com/scl/fi/rgo4t1kboucs3fhpdiv14/jordan-fairless-studio-2-2026-1200x1200.webp?rlkey=y703bw7m84axy8flphhpvn906&raw=1"
          description="Jordan Fairless is a bassist as well as a pioneer in DIY touring and production. He is the former bassist and co-founding member of Spafford and currently writes and records with his new project, Big Deep. Jordan is the newest member of Weird Phishes, arriving in summer 2026 and helping bring the band to new heights ever since."
        />
        <BandMember
          name="PJ Holaday"
          instrument="Drums"
          img="https://www.dropbox.com/s/5uw8ntjete5h27u/pj.jpg?raw=1"
          description={`PJ is known professionally throughout the northeast as a passionate, captivating performer and motivator who has devoted his life to music education, performance and therapy. He has toured with theater productions, including "A Night With Janis Joplin" and "Charlie Brown Jazz Christmas.`}
        />
      </div>
      <div
        class="flex justify-around items-start space-x-4 flex-col items-center space-y-8 md:flex-row md:space-y-0"
      >
        <BandMember
          name="Derek Dupuis (AKA D-Rokk)"
          instrument="Keys/Vocals"
          img="https://www.dropbox.com/s/tc6n960akfiohby/d-rokk.jpg?raw=1"
          description={`Derek "D-Rokk" Dupuis is a lifelong multi-instrumentalist and vocalist. He also performs with the Video Game Orchestra, The Wild Versatile, and records solo music as a one-man-band. Though soft-spoken upon first glance, his mojo and unexpected dance moves have quickly become a sought-after highlight of any Weird Phishes performance.`}
        />
      </div>
    </div>
  </div>
  <h2 class="pt-12 text-center">
    <a class="link" href="/epk">Click here for the Weird Phishes EPK</a>
  </h2>
</div>

<style>
</style>
