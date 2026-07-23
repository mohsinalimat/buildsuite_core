<script setup>
// Petty Cash — the LIVE part of Project Finance. Request → Disburse (posts a Journal Entry
// server-side) → reverse. Everything else in the finance workspace is mock data.

import { computed, reactive, ref } from "vue";
import { useSessionStore } from "@/stores/session";
import { useConfirm } from "@/composables/useConfirm";
import { showToast } from "@/utils/appToast";
import { useDocTypeList } from "@/composables/useDocTypeList";
import {
	pettyCashCanDisburse,
	savePettyCash,
	disbursePettyCash,
	undisbursePettyCash,
	cancelPettyCash,
	pettyCashHolderBalances,
} from "@/data/pettyCashApi";
import DeskPage from "@/components/desk/DeskPage.vue";
import DeskField from "@/components/desk/DeskField.vue";
import DeskInput from "@/components/desk/DeskInput.vue";
import DeskLinkPicker from "@/components/desk/DeskLinkPicker.vue";
import StatusBadge from "@/components/StatusBadge.vue";
import { fmtDate, fmtINR } from "@/utils/format";

const session = useSessionStore();
const confirmDialog = useConfirm();

const canDisburse = ref(false);
pettyCashCanDisburse()
	.then((r) => (canDisburse.value = !!r.can_disburse))
	.catch(() => {});

const res = useDocTypeList("Petty Cash Request", {
	fields: [
		"name",
		"project",
		"requested_by",
		"request_date",
		"amount",
		"purpose",
		"status",
		"company",
		"paid_from",
		"disbursed_by",
	],
	orderBy: "request_date desc",
	pageLength: 0,
	cache: "buildsuite-petty-cash-list",
});
const all = computed(() => res.data || []);

const tab = ref("disburse");
const search = ref("");
const statusFilter = ref("");
const tabs = computed(() => [
	...(canDisburse.value ? [{ id: "disburse", label: "To Disburse", count: requested.value.length, alert: true }] : []),
	{ id: "all", label: "All Requests", count: all.value.length },
	{ id: "balances", label: "Balances", count: null },
	{ id: "mine", label: "My Requests", count: mine.value.length },
]);
if (!canDisburse.value) tab.value = "mine";

// Disburse queue — oldest first, so the longest-waiting request is actioned first.
const requested = computed(() =>
	all.value
		.filter((r) => r.status === "Requested")
		.slice()
		.sort((a, b) => (a.request_date || "").localeCompare(b.request_date || "")),
);
const mine = computed(() => all.value.filter((r) => r.requested_by === session.user));
const filteredAll = computed(() => {
	const q = search.value.trim().toLowerCase();
	return all.value.filter(
		(r) =>
			(!statusFilter.value || r.status === statusFilter.value) &&
			(!q ||
				(r.name || "").toLowerCase().includes(q) ||
				(r.purpose || "").toLowerCase().includes(q) ||
				(r.requested_by || "").toLowerCase().includes(q) ||
				(r.project || "").toLowerCase().includes(q)),
	);
});

// --- balances ---
const balances = ref([]);
async function loadBalances() {
	try {
		balances.value = await pettyCashHolderBalances();
	} catch (err) {
		showToast(err.message || "Failed to load balances", "error");
	}
}
loadBalances();

// --- request modal ---
const reqForm = reactive({ open: false, project: "", amount: 0, purpose: "", saving: false });
function openRequest() {
	Object.assign(reqForm, { open: true, project: "", amount: 0, purpose: "", saving: false });
}
async function submitRequest() {
	if (!reqForm.project) return showToast("Pick a project.", "error");
	if (!(Number(reqForm.amount) > 0)) return showToast("Enter an amount.", "error");
	if (!reqForm.purpose.trim()) return showToast("Enter a purpose.", "error");
	reqForm.saving = true;
	try {
		await savePettyCash({ project: reqForm.project, amount: reqForm.amount, purpose: reqForm.purpose });
		reqForm.open = false;
		res.reload?.();
		showToast("Petty cash requested.");
	} catch (err) {
		showToast(err.message || "Failed to save", "error");
	} finally {
		reqForm.saving = false;
	}
}

// --- disburse modal ---
const disb = reactive({ open: false, row: null, paidFrom: "", saving: false });
function openDisburse(row) {
	Object.assign(disb, { open: true, row, paidFrom: "", saving: false });
}
async function confirmDisburse() {
	if (!disb.paidFrom) return showToast("Pick the account to pay from.", "error");
	disb.saving = true;
	try {
		await disbursePettyCash(disb.row.name, disb.paidFrom);
		disb.open = false;
		res.reload?.();
		loadBalances();
		showToast("Disbursed — Journal Entry posted.");
	} catch (err) {
		showToast(err.message || "Disburse failed", "error");
	} finally {
		disb.saving = false;
	}
}

async function onUndisburse(row) {
	const ok = await confirmDialog({
		title: "Reverse disbursement?",
		message: `Cancel the Journal Entry for ${row.name} and revert it to Requested?`,
		confirmLabel: "Reverse",
		destructive: true,
	});
	if (!ok) return;
	try {
		await undisbursePettyCash(row.name);
		res.reload?.();
		loadBalances();
		showToast("Disbursement reversed.");
	} catch (err) {
		showToast(err.message || "Reverse failed", "error");
	}
}
async function onWithdraw(row) {
	const ok = await confirmDialog({
		title: "Withdraw request?",
		message: `Cancel your petty cash request ${row.name}?`,
		confirmLabel: "Withdraw",
		destructive: true,
	});
	if (!ok) return;
	try {
		await cancelPettyCash(row.name);
		res.reload?.();
		showToast("Request withdrawn.");
	} catch (err) {
		showToast(err.message || "Withdraw failed", "error");
	}
}

function accountFilters(company) {
	return [
		["account_type", "in", ["Bank", "Cash"]],
		["is_group", "=", 0],
		["company", "=", company],
	];
}

const breadcrumbs = [
	{ label: "BuildSuite Core", to: "/" },
	{ label: "Project Finance", to: "/project-finance" },
	{ label: "Petty Cash" },
];
</script>

<template>
	<DeskPage title="Petty Cash" :breadcrumbs="breadcrumbs">
		<template #actions>
			<button type="button" class="desk-save-btn" @click="openRequest">+ Request</button>
		</template>

		<p class="text-xs text-ink-600 mb-4">
			Advances to site holders. Spend is logged separately under <span class="font-medium text-ink-700">Expenses</span>.
		</p>

		<!-- tabs -->
		<div class="border-b border-ink-200 flex overflow-x-auto scrollbar-thin mb-4">
			<button
				v-for="t in tabs"
				:key="t.id"
				type="button"
				class="px-3 py-2 text-xs font-medium whitespace-nowrap"
				:class="tab === t.id ? 'text-brand-600' : 'text-ink-600 hover:text-ink-900'"
				:style="tab === t.id ? 'border-bottom: 2px solid currentColor; margin-bottom: -1px;' : 'border-bottom: 2px solid transparent; margin-bottom: -1px;'"
				@click="tab = t.id"
			>
				{{ t.label
				}}<span
					v-if="t.count !== null"
					class="ml-1 tabular-nums"
					:class="t.alert && t.count > 0 ? 'text-warning-700 font-semibold' : 'text-ink-400'"
					>({{ t.count }})</span
				>
			</button>
		</div>

		<!-- To Disburse -->
		<div v-if="tab === 'disburse'" class="bg-white border border-ink-200 rounded-lg overflow-x-auto">
			<table class="w-full text-xs" style="min-width: 720px">
				<thead class="bg-ink-50 text-ink-500 uppercase tracking-wider text-[10px]">
					<tr><th class="text-left px-3 py-2">Holder</th><th class="text-left px-3 py-2">Purpose</th><th class="text-left px-3 py-2">Project</th><th class="text-left px-3 py-2">Date</th><th class="text-right px-3 py-2">Amount</th><th></th></tr>
				</thead>
				<tbody>
					<tr v-for="row in requested" :key="row.name" class="border-t border-ink-100 hover:bg-brand-50/40">
						<td class="px-3 py-2 text-ink-900">{{ row.requested_by }}</td>
						<td class="px-3 py-2 text-ink-700">{{ row.purpose }}</td>
						<td class="px-3 py-2 text-ink-500">{{ row.project }}</td>
						<td class="px-3 py-2 text-ink-500">{{ fmtDate(row.request_date) }}</td>
						<td class="px-3 py-2 text-right tabular-nums font-medium text-ink-900">{{ fmtINR(row.amount) }}</td>
						<td class="px-3 py-2 text-right">
							<button type="button" class="text-[11px] px-2 py-0.5 border border-brand-300 bg-brand-50 text-brand-700 rounded" @click="openDisburse(row)">Disburse</button>
						</td>
					</tr>
					<tr v-if="!requested.length"><td colspan="6" class="px-3 py-8 text-center text-ink-400 italic">Nothing awaiting disbursement.</td></tr>
				</tbody>
			</table>
		</div>

		<!-- All Requests -->
		<template v-else-if="tab === 'all'">
			<div class="flex items-center gap-2 flex-wrap mb-3">
				<input v-model="search" type="text" placeholder="Search purpose, holder, project…" class="text-xs px-2.5 py-1.5 border border-ink-200 rounded-md focus:outline-none focus:ring-2 focus:ring-brand-200 focus:border-brand-400 w-64 max-w-full" />
				<select v-model="statusFilter" class="text-xs px-2 py-1.5 border border-ink-200 rounded-md focus:outline-none focus:ring-2 focus:ring-brand-200">
					<option value="">All statuses</option>
					<option value="Requested">Requested</option>
					<option value="Disbursed">Disbursed</option>
					<option value="Cancelled">Cancelled</option>
				</select>
				<span class="text-[11px] text-ink-400 ml-auto">{{ filteredAll.length }} request{{ filteredAll.length === 1 ? "" : "s" }}</span>
			</div>
			<div class="bg-white border border-ink-200 rounded-lg overflow-x-auto">
				<table class="w-full text-xs" style="min-width: 860px">
					<thead class="bg-ink-50 text-ink-500 uppercase tracking-wider text-[10px]">
						<tr><th class="text-left px-3 py-2">ID</th><th class="text-left px-3 py-2">Holder</th><th class="text-left px-3 py-2">Purpose</th><th class="text-left px-3 py-2">Project</th><th class="text-left px-3 py-2">Date</th><th class="text-left px-3 py-2">From account</th><th class="text-right px-3 py-2">Amount</th><th class="text-left px-3 py-2">Status</th><th></th></tr>
					</thead>
					<tbody>
						<tr v-for="row in filteredAll" :key="row.name" class="border-t border-ink-100 hover:bg-brand-50/30">
							<td class="px-3 py-2 font-mono text-ink-400 text-[10px]">{{ row.name }}</td>
							<td class="px-3 py-2 text-ink-900">{{ row.requested_by }}</td>
							<td class="px-3 py-2 text-ink-700">{{ (row.purpose || "").slice(0, 60) }}</td>
							<td class="px-3 py-2 text-ink-500">{{ row.project }}</td>
							<td class="px-3 py-2 text-ink-500">{{ fmtDate(row.request_date) }}</td>
							<td class="px-3 py-2 text-ink-500">{{ row.status === "Disbursed" ? row.paid_from : "—" }}</td>
							<td class="px-3 py-2 text-right tabular-nums font-medium text-ink-900">{{ fmtINR(row.amount) }}</td>
							<td class="px-3 py-2"><StatusBadge :status="row.status" /></td>
							<td class="px-3 py-2 text-right">
								<div class="flex justify-end gap-2">
									<button v-if="row.status === 'Requested' && canDisburse" type="button" class="text-[11px] px-2 py-0.5 border border-brand-300 bg-brand-50 text-brand-700 rounded" @click="openDisburse(row)">Disburse</button>
									<button v-if="row.status === 'Disbursed' && canDisburse" type="button" class="text-[11px] px-2 py-0.5 border border-ink-200 text-danger-700 rounded" @click="onUndisburse(row)">Reverse</button>
								</div>
							</td>
						</tr>
						<tr v-if="!filteredAll.length"><td colspan="9" class="px-3 py-8 text-center text-ink-400 italic">{{ res.loading ? "Loading…" : "No requests match." }}</td></tr>
					</tbody>
				</table>
			</div>
		</template>

		<!-- Balances -->
		<div v-else-if="tab === 'balances'" class="bg-white border border-ink-200 rounded-lg overflow-hidden">
			<table class="w-full text-xs">
				<thead class="bg-ink-50 text-ink-500 uppercase tracking-wider text-[10px]">
					<tr><th class="text-left px-3 py-2">Holder</th><th class="text-right px-3 py-2">Disbursed (float out)</th></tr>
				</thead>
				<tbody>
					<tr v-for="b in balances" :key="b.holder" class="border-t border-ink-100 hover:bg-brand-50/40">
						<td class="px-3 py-2 text-ink-900">{{ b.holder }}</td>
						<td class="px-3 py-2 text-right tabular-nums font-medium">{{ fmtINR(b.disbursed) }}</td>
					</tr>
					<tr v-if="!balances.length"><td colspan="2" class="px-3 py-8 text-center text-ink-400 italic">No disbursements yet.</td></tr>
				</tbody>
			</table>
			<p class="px-3 py-2 text-[11px] text-ink-400 border-t border-ink-100">
				Verified spend against these floats is tracked on the Expenses tab.
			</p>
		</div>

		<!-- My Requests -->
		<div v-else class="bg-white border border-ink-200 rounded-lg overflow-x-auto">
			<table class="w-full text-xs" style="min-width: 640px">
				<thead class="bg-ink-50 text-ink-500 uppercase tracking-wider text-[10px]">
					<tr><th class="text-left px-3 py-2">Date</th><th class="text-left px-3 py-2">Purpose</th><th class="text-left px-3 py-2">Project</th><th class="text-right px-3 py-2">Amount</th><th class="text-left px-3 py-2">Status</th><th></th></tr>
				</thead>
				<tbody>
					<tr v-for="row in mine" :key="row.name" class="border-t border-ink-100">
						<td class="px-3 py-2 text-ink-500">{{ fmtDate(row.request_date) }}</td>
						<td class="px-3 py-2 text-ink-900">{{ row.purpose }}</td>
						<td class="px-3 py-2 text-ink-500">{{ row.project }}</td>
						<td class="px-3 py-2 text-right tabular-nums font-medium text-ink-900">{{ fmtINR(row.amount) }}</td>
						<td class="px-3 py-2"><StatusBadge :status="row.status" /></td>
						<td class="px-3 py-2 text-right">
							<button v-if="row.status === 'Requested'" type="button" class="text-[11px] text-danger-600 hover:underline" @click="onWithdraw(row)">Withdraw</button>
						</td>
					</tr>
					<tr v-if="!mine.length"><td colspan="6" class="px-3 py-8 text-center text-ink-400 italic">You haven't raised any petty-cash requests.</td></tr>
				</tbody>
			</table>
		</div>

		<!-- request modal -->
		<div v-if="reqForm.open" class="fixed inset-0 z-50 flex items-center justify-center bg-black/30 p-4" @click.self="reqForm.open = false">
			<div class="bg-white rounded-lg shadow-xl w-full max-w-md p-5">
				<h3 class="text-sm font-semibold text-ink-900 mb-4">Request petty cash</h3>
				<div class="space-y-3">
					<DeskField label="Project" required>
						<DeskLinkPicker v-model="reqForm.project" doctype="Project" label-field="project_name" value-field="name" placeholder="Pick a project…" />
					</DeskField>
					<DeskField label="Amount" required><DeskInput v-model.number="reqForm.amount" type="number" min="0" /></DeskField>
					<DeskField label="Purpose" required><DeskInput v-model="reqForm.purpose" placeholder="What is it for?" /></DeskField>
				</div>
				<div class="flex justify-end gap-2 mt-5">
					<button class="desk-btn" @click="reqForm.open = false">Cancel</button>
					<button class="desk-save-btn" :disabled="reqForm.saving" @click="submitRequest">{{ reqForm.saving ? "Saving…" : "Request" }}</button>
				</div>
			</div>
		</div>

		<!-- disburse modal -->
		<div v-if="disb.open" class="fixed inset-0 z-50 flex items-center justify-center bg-black/30 p-4" @click.self="disb.open = false">
			<div class="bg-white rounded-lg shadow-xl w-full max-w-md p-5">
				<h3 class="text-sm font-semibold text-ink-900 mb-1">Disburse {{ fmtINR(disb.row?.amount) }}</h3>
				<p class="text-xs text-ink-500 mb-4">to {{ disb.row?.requested_by }} · posts a Journal Entry (Dr Petty Cash / Cr the account).</p>
				<DeskField label="Pay from" required>
					<DeskLinkPicker
						v-model="disb.paidFrom"
						doctype="Account"
						label-field="name"
						value-field="name"
						:filters="accountFilters(disb.row?.company)"
						placeholder="Bank / Cash account…"
					/>
				</DeskField>
				<div class="flex justify-end gap-2 mt-5">
					<button class="desk-btn" @click="disb.open = false">Cancel</button>
					<button class="desk-save-btn" :disabled="disb.saving" @click="confirmDisburse">{{ disb.saving ? "Posting…" : "Disburse" }}</button>
				</div>
			</div>
		</div>
	</DeskPage>
</template>
