```tsx
import { defineComponent, onBeforeUnmount, onMounted, ref, type CSSProperties } from 'vue'

import { SlotMachine, type SlotMachineConfig } from 'lucky-canvas-kai'

const slotMachineConfig: SlotMachineConfig = {
  width: '240px',
  height: '240px',
  blocks: [
    { padding: '10px', background: ' #aaa' }
  ],
  slots: [
    { speed: 90 }
  ],
  prizes: [
    {
      background: '#ddd',
      borderRadius: '10px',
      imgs: [{
        width: '60%',
        top: '25%',
        src: 'https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpot7HxfDhjxszJemkV092lnYmGmOHLPr7Vn35c18lwmO7Eu92milbl-BZsZGiiLNKdJFc8Mg7V_1S_xuzshZK97c_In3pruCJx4X_D30vgyZM--n4'
      }]
    },
    {
      background: '#ddd',
      borderRadius: '10px',
      imgs: [{
        width: '60%',
        top: '25%',
        src: 'https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpot7HxfDhnwMzJemkV0920h5SZlvTgDLPUl31I18lwmO7Eu9WkjFHtqktvMmzyJ9PBew45MFrR_Fjsyeq5g8O1uZvNmCNhuSgktHbD30vg7voGZEA'
      }]
    },
    {
      background: '#ddd',
      borderRadius: '10px',
      imgs: [{
        width: '60%',
        top: '25%',
        src: 'https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgpoo6m1FBRp3_bGcjhQ09-jq5WYh8j3Jq_um25V4dB8teXA54vwxle2qRA4YzyiI46SIA45N1rSqFS9l-jpgsDqv5WcmCAyvCMh5X3cnBKpwUYblsbKgI4'
      }]
    },
    {
      background: '#ddd',
      borderRadius: '10px',
      imgs: [{
        width: '60%',
        top: '25%',
        src: 'https://steamcommunity-a.akamaihd.net/economy/image/-9a81dlWLwJ2UUGcVs_nsVtzdOEdtWwKGZZLQHTxDZ7I56KU0Zwwo4NUX4oFJZEHLbXH5ApeO4YmlhxYQknCRvCo04DEVlxkKgposbaqKAxf0Ob3djFN79eJkZmOlPj6J7rSglRc7cF4n-T--Y3nj1H6-kM5NzrwJNTHdlQ8Y1uF-Qfskuq-jZbvuZvKm3pmvici4nfeyUG1iAYMMLJ0uEWB8A'
      }]
    },
  ],
  defaultConfig: {
    mode: 'horizontal',
    rowSpacing: 0,
    colSpacing: 10,
    accelerationTime: 1000,
    decelerationTime: 2000,
    direction: -1
  }
}

const useSlotMachine = () => {
  const slotMachineDivRef = ref<HTMLDivElement>()
  const slotMachine = {
    instance: null as SlotMachine | null
  }

  const init = (config: SlotMachineConfig) => {
    slotMachine.instance = new SlotMachine({
      flag: 'WEB',
      divElement: slotMachineDivRef.value!,
      rAF: window.requestAnimationFrame,
      setTimeout: window.setTimeout,
      setInterval: window.setInterval,
      clearTimeout: window.clearTimeout,
      clearInterval: window.clearInterval,
    }, config)

    slotMachine.instance.init()
  }

  const play = () => {
    slotMachine.instance?.play()
  }

  const stop = (index: number, offset: number = 0) => {
    slotMachine.instance?.stop(index, offset)
  }

  const destory = () => {
    slotMachine.instance?.clearCanvas()
    slotMachine.instance?.init()
    slotMachine.instance = null
  }

  return {
    divRef: slotMachineDivRef,
    instance: slotMachine.instance,
    init,
    play,
    stop,
    destory
  }
}

const SmVue = defineComponent({
  setup() {
    const slotMachine = useSlotMachine()

    onMounted(() => {

      setTimeout(() => {
        slotMachine.init(slotMachineConfig)
        setTimeout(() => {
          slotMachine.play()
        }, 0)
      }, 0)
      setTimeout(() => {
        slotMachine.stop(0, 0)
      }, 1300)
    })

    onBeforeUnmount(slotMachine.destory)

    return () => (
      <div ref={slotMachine.divRef}>
      </div>
    )
  }
})

const AppView = defineComponent({
  components: {
    SmVue
  },
  setup() {
    const wrapStyle: CSSProperties = {
      display: 'flex',
      flexDirection: 'column',
      gap: '0 10px',
      width: 'fit-content',
      position: 'relative'
    }

    return () => {
      const key = +new Date()
      return (
        <div style={wrapStyle}>
          <sm-vue key={key}></sm-vue>
        </div>
      )
    }
  }
})

export default AppView
```