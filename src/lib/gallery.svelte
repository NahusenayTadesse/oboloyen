<script lang="ts">
  import Lightbox from "./lightbox.svelte";

  interface GalleryItem {
    id: number;
    thumb: string;
    full: string;
    alt: string;
  }

  const imageGallery = (count: number, name: string): GalleryItem[] => {
    return Array.from({ length: count }, (_, i) => {
      const id = i + 1;
      return {
        id: id,
        thumb: `/images/${name}(${id})-thumb.webp`,
        full: `/images/${name}(${id}).webp`,
        alt: `${name?.toLocaleUpperCase()} Image ${id}`,
      };
    });
  };

  let gallery = $state(
    shuffle([
      ...imageGallery(74, "image"),
      ...imageGallery(10, "coffee "),
      ...imageGallery(33, "new"),
      ...imageGallery(19, "ob"),
    ]),
  );

  function shuffle<T>(arr: T[]): T[] {
    const a = [...arr];
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  /* 3.  light-box state -------------------------------------------------- */
  let selectedIndex = $state(-1);
  let isLightboxOpen = $derived(selectedIndex !== -1);

  function openLightbox(index: number) {
    selectedIndex = index;
  }
  function closeLightbox() {
    selectedIndex = -1;
  }

  /* 4.  keyboard nav ----------------------------------------------------- */
  function handleKeydown(e: KeyboardEvent) {
    if (!isLightboxOpen) return;
    if (e.key === "ArrowLeft") {
      selectedIndex = (selectedIndex - 1 + gallery.length) % gallery.length;
    } else if (e.key === "ArrowRight") {
      selectedIndex = (selectedIndex + 1) % gallery.length;
    } else if (e.key === "Escape") {
      closeLightbox();
    }
  }
</script>

<svelte:window onkeydown={handleKeydown} />

<!-- 5.  thumbnail grid ---------------------------------------------------- -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {#each gallery as image, index}
    <div
      class="cursor-pointer group overflow-hidden rounded-lg bg-secondary"
      role="button"
      tabindex="0"
      onclick={() => openLightbox(index)}
      onkeydown={(e) => e.key === "Enter" && openLightbox(index)}
    >
      <img
        src={image.thumb}
        alt={image.alt}
        loading="lazy"
        class="w-full h-64 object-cover transition-transform duration-300 group-hover:scale-110"
      />
    </div>
  {/each}
</div>

{#if isLightboxOpen}
  <Lightbox
    images={gallery.map((i) => ({ src: i.full, alt: i.alt }))}
    currentIndex={selectedIndex}
    onClose={closeLightbox}
    onNext={() => (selectedIndex = (selectedIndex + 1) % gallery.length)}
    onPrev={() =>
      (selectedIndex = (selectedIndex - 1 + gallery.length) % gallery.length)}
  />
{/if}
