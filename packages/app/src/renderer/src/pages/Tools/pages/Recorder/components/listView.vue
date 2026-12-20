<template>
  <n-table :bordered="false" :single-line="false">
    <thead>
      <tr>
        <th v-if="isColumnVisible('channelId')">房间号</th>
        <th v-if="isColumnVisible('owner')">主播名</th>
        <th v-if="isColumnVisible('remark')">备注</th>
        <th v-if="isColumnVisible('roomTitle')">标题</th>
        <th v-if="isColumnVisible('living')" @click="handleSort('living')" class="sortable-header">
          直播状态
          <n-icon
            size="14"
            class="sort-icon"
            :class="{
              active: sortField === 'living',
              asc: sortDirections.living === 'asc',
            }"
          >
            <ArrowUpOutline></ArrowUpOutline>
          </n-icon>
        </th>
        <th v-if="isColumnVisible('state')" @click="handleSort('state')" class="sortable-header">
          录制状态
          <n-icon
            size="14"
            class="sort-icon"
            :class="{
              active: sortField === 'state',
              asc: sortDirections.state === 'asc',
            }"
          >
            <ArrowUpOutline></ArrowUpOutline>
          </n-icon>
        </th>
        <td v-if="isColumnVisible('recordParams')">录制参数</td>
        <th v-if="isColumnVisible('lastRecordTime')">上次录制</th>
        <th
          v-if="isColumnVisible('monitorStatus')"
          @click="handleSort('monitorStatus')"
          class="sortable-header"
        >
          监听状态
          <n-icon
            size="14"
            class="sort-icon"
            :class="{
              active: sortField === 'monitorStatus',
              asc: sortDirections.monitorStatus === 'asc',
            }"
          >
            <ArrowUpOutline></ArrowUpOutline>
          </n-icon>
        </th>
        <th v-if="isColumnVisible('actions')">操作</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="item in props.list" :key="item.channelId">
        <td v-if="isColumnVisible('channelId')">
          <a class="link" target="_blank" :href="item.channelURL">{{ item.channelId }}</a>
        </td>
        <td v-if="isColumnVisible('owner')">
          <div style="display: flex; align-items: center">
            <img
              :src="item.avatar"
              referrerpolicy="no-referrer"
              style="width: 25px; height: 25px; border-radius: 50%; margin-right: 4px"
            />
            <span>{{ item.owner || item.remarks }}</span>
          </div>
        </td>
        <td v-if="isColumnVisible('remark')">{{ item.remarks }}</td>
        <td v-if="isColumnVisible('roomTitle')">{{ item.roomTitle }}</td>
        <td
          v-if="isColumnVisible('living')"
          :style="{
            color: item.living ? 'skyblue' : 'normal',
          }"
        >
          {{ item.living ? "直播中" : "未开始" }}
        </td>
        <td
          v-if="isColumnVisible('state')"
          :class="{
            recording: item.state === 'recording',
            error: item.state === 'check-error',
            'title-blocked': item.state === 'title-blocked',
            'charge-skipped': item.state === 'charge-skipped',
          }"
        >
          {{
            item.state === "charge-skipped"
              ? ["paid", "guard"].includes(item.liveInfo?.liveType ?? "")
                ? "付费直播 / 无法录制"
                : "无法录制"
              : stateMap[item.state]
          }}
        </td>
        <td v-if="isColumnVisible('recordParams')" :title="item?.recordHandle?.url">
          {{
            item.state === "recording"
              ? `${item.area}/${item.usedSource}/${item.usedStream}/${item?.recordHandle?.recorderType}`
              : ""
          }}
        </td>
        <td v-if="isColumnVisible('lastRecordTime')">
          {{ item?.extra?.lastRecordTime ? formatTime(item?.extra?.lastRecordTime) : "-" }}
        </td>
        <td v-if="isColumnVisible('monitorStatus')">
          {{
            item.disableAutoCheck
              ? "手动"
              : `自动${item.tempStopIntervalCheck && !item.disableAutoCheck ? "(跳过本场)" : ""}`
          }}
        </td>
        <td v-if="isColumnVisible('actions')">
          <div class="actions-cell">
            <slot name="watchLive" :item="item"></slot>
            <n-button
              v-if="item.state === 'recording'"
              size="small"
              type="error"
              @click="emit('stopRecord', item.id)"
              >停止</n-button
            >
            <n-button v-else size="small" class="btn-start" @click="emit('startRecord', item.id)"
              >开始</n-button
            >

            <n-popover placement="right-start" trigger="hover">
              <template #trigger>
                <n-button size="small" class="btn-ops">操作</n-button>
              </template>
              <slot name="action" :item="item"></slot>
            </n-popover>
          </div>
        </td>
      </tr>
    </tbody>
  </n-table>
</template>

<script setup lang="ts">
import { formatTime } from "@renderer/utils";
import { ArrowUpOutline } from "@vicons/ionicons5";

interface Props {
  list: any[];
  sortField: string;
  sortDirections: {
    living: string;
    state: string;
    monitorStatus: string;
  };
  visibleColumns?: string[];
}

const props = withDefaults(defineProps<Props>(), {
  list: () => [],
  sortField: "",
  sortDirections: () => ({
    living: "desc",
    state: "desc",
    monitorStatus: "desc",
  }),
  visibleColumns: () => [],
});

// 检查列是否可见
const isColumnVisible = (columnKey: string) => {
  if (!props.visibleColumns || props.visibleColumns.length === 0) {
    return true; // 如果没有配置，则显示所有列
  }
  return props.visibleColumns.includes(columnKey);
};

const emit = defineEmits<{
  (e: "sort", field: string): void;
  (e: "startRecord", channelId: string): void;
  (e: "stopRecord", channelId: string): void;
}>();

const handleSort = (field: string) => {
  emit("sort", field);
};

const stateMap = {
  idle: "空闲",
  recording: "录制中",
  "check-error": "检查错误",
  "stopping-record": "停止中",
  "title-blocked": "标题屏蔽",
  "charge-skipped": "无法录制",
};
</script>

<style scoped lang="less">
.link {
  text-decoration: none;
  color: inherit;
}
.actions-cell {
  display: flex;
  align-items: center;
  gap: 10px;
  white-space: nowrap;
}
.btn-ops {
  --n-text-color: #999 !important;
  --n-border: 1px solid #999 !important;
  --n-text-color-hover: skyblue !important;
  --n-border-hover: 1px solid skyblue !important;
  --n-color-hover: transparent !important;
  --n-text-color-pressed: skyblue !important;
  --n-border-pressed: 1px solid skyblue !important;
  --n-color-pressed: transparent !important;
  --n-text-color-focus: skyblue !important;
  --n-border-focus: 1px solid skyblue !important;
  --n-color-focus: transparent !important;
}
.btn-start {
  --n-text-color-hover: #ff4d4f !important;
  --n-border-hover: 1px solid #ff4d4f !important;
  --n-color-hover: transparent !important;
  --n-text-color-pressed: #ff4d4f !important;
  --n-border-pressed: 1px solid #ff4d4f !important;
  --n-color-pressed: transparent !important;
}
.recording {
  color: #ff4d4f;
}
.error,
.title-blocked {
  color: #ff4d4f;
}
.sort-icon {
  cursor: pointer;

  margin-left: 0px;
  color: #ccc; /* 默认未激活颜色 */
  transition: fill 0.2s;
  vertical-align: middle;
  transition: all 0.2s;

  &.active {
    color: #36ad6a; /* 激活状态颜色 */
  }
  &.asc {
    transform: rotate(180deg);
  }
}

tr:hover {
  > td {
    background-color: var(--n-th-color);
  }
}
</style>
