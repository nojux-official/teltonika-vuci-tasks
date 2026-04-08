<template>
  <div class="example" style="padding: 24px; display: flex; flex-direction: column; align-items: stretch; width: 100%;">
    <vuci-typed-section
      ref="typedSection"
      uci-config="task-components"
      type="interface"
      :columns="columns"
    >
      <template #name="{ s }">
        {{ s.name }}
      </template>
      
      <template #address="{ s }">
        {{ s.address }}
      </template>
      
      <template #netmask="{ s }">
        {{ s.netmask }}
      </template>

      <template #action="{ s }">
        <a-button size="small" @click="showModal(s)">Edit</a-button>
        <a-button size="small" danger @click="handleDelete(s['.name'])">Delete</a-button>
      </template>
      
    </vuci-typed-section>

    <div style="display:flex; ">
      <a-form layout="inline">
        <a-form-item label="Interface name" style="font-size: 16px;">
          <a-input v-model="name" size="large" style="width: 220px" placeholder="e.g. lan"/>
        </a-form-item>
        <a-button size="large" :disabled="!name"
          @click="handleCreate()">Create
        </a-button>
      </a-form>
    </div>

    <a-modal
      v-model="isModalOpen"
      :title="'Edit ' + modalValues.name"
      @ok="handleSave"
      @cancel="handleReject"
    >
      <a-form>
        <a-form-item label="Interface name">
          <a-input v-model="modalValues.name" />
        </a-form-item>
        <a-form-item label="Protocol">
          <a-select v-model="modalValues.proto">
            <a-select-option value="dhcp" default>
              DHCP
            </a-select-option>
            <a-select-option value="static">
              Static
            </a-select-option>
          </a-select>
        </a-form-item>
        <a-form-item label="Address" v-show="modalValues.proto=='static'">
          <a-input v-model="modalValues.address" />
        </a-form-item>
        <a-form-item label="Netmask" v-show="modalValues.proto=='static'">
          <a-input v-model="modalValues.netmask" />
        </a-form-item>
        <a-form-item label="Gateway" v-show="modalValues.proto=='static'">
          <a-input v-model="modalValues.gateway" />
        </a-form-item>
        <a-form-item v-for="(item, i) in modalValues.dns" v-show="modalValues.proto=='static'" :key="i">
          <a-input v-model="modalValues.dns[i]" placeholder="Enter DNS server" />
          <a-button @click="modalValues.dns.splice(i, 1)">Remove</a-button>
        </a-form-item>
        <a-button v-show="modalValues.proto=='static'" @click="modalValues.dns.push('')">Add DNS</a-button>
      </a-form>
    </a-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isModalOpen: false,
      modalValues: {},
      name: '',
      page: 1,
      totalPages: 1
    };
  },

  computed: {
    columns () {
      return [
        {
          name: 'name',
          label: 'Interface name'
        },
        {
          name: 'address',
          label: 'Address'
        },
        {
          name: 'netmask',
          label: 'Netmask'
        },
        {
          name: 'action',
          label: 'Actions',
          width: 200
        }
      ]
    },
  },
  methods: {
    handleCreate() {
      if (!this.name) return;
      
      const id = this.$uci.add('task-components', 'interface', this.name);
      
      this.$uci.set('task-components', id, 'name', this.name);
      this.$uci.set('task-components', id, 'proto', 'static');
      
      this.$uci.save().then(() => {
        this.$uci.apply();
        this.$message.success('Interface created successfully');
        this.name = '';
        
        return this.reload();
      }).then(() => {
        const s = this.$uci.get('task-components', id);
        this.showModal(s);
      }).catch(err => {
        this.$message.error('Failed to create interface: ' + err.message);
      });
    },

    handleSave() {
      
      const id = this.modalValues.key;
      const name = this.modalValues.name;
      const proto = this.modalValues.proto;
      const address = this.modalValues.address;
      const netmask = this.modalValues.netmask;
      const gateway = this.modalValues.gateway;
      const dns = this.modalValues.dns;

      this.$uci.set('task-components', id, 'name', name);
      this.$uci.set('task-components', id, 'proto', proto);
      this.$uci.set('task-components', id, 'address', address);
      this.$uci.set('task-components', id, 'netmask', netmask);
      this.$uci.set('task-components', id, 'gateway', gateway);
      this.$uci.set('task-components', id, 'dns', dns);

      this.$uci.save().then(() => {
        this.$uci.apply();
        this.isModalOpen = false;
        this.$message.success('Interface updated successfully');
        return this.reload();
      }).catch(err => {
        this.$message.error('Failed to update interface: ' + err.message);
      });
    },

    handleDelete(id) {
      this.$confirm({
        title: 'Are you sure you want to delete this interface?',
        content: 'This action cannot be undone.',
        onOk: () => {
          this.$uci.del('task-components', id);
          this.$uci.save().then(() => {
            return this.$uci.apply();
          }).then(() => {
            this.$message.success('Interface deleted successfully');
            return this.reload();
          }).catch(err => {
            this.$message.error('Failed to delete interface: ' + err.message);
          });
        }
      });
    },

    showModal(s) {
      let dnsArray = [];
      if (Array.isArray(s.dns)) {
        dnsArray = s.dns;
      } else if (s.dns) {
        dnsArray = [s.dns];
      }
      
      this.modalValues = {
        key: s['.name'],
        name: s.name || '',
        proto: s.proto || 'static',
        address: s.address || '',
        netmask: s.netmask || '',
        gateway: s.gateway || '',
        dns: dnsArray
      };
      this.isModalOpen = true;
    },

    hideModal() {
      this.reload();
      this.isModalOpen = false;
    },

    handleReject() {
      this.isModalOpen = false;
      this.reload();
    },

    reload() {
      delete this.$uci.state.values['task-components'];
      return this.$uci.load('task-components').then(() => {
        this.$refs.typedSection.load();
      });
    },
  }
}
</script>
