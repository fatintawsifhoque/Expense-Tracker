<template>
  <section class="min-h-screen w-full flex items-center justify-center bg-linear-to-br from-cyan-900 via-blue-900 to-teal-900 p-4 font-poppins">
    <div class="w-full max-w-2xl bg-white/10 backdrop-blur-xl rounded-3xl shadow-2xl p-8 md:p-10 border border-white/20 transition-all duration-300">
      <div class="mb-8 text-center">
        <div class="flex items-center justify-center gap-3 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 md:h-12 md:w-12 text-cyan-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <h1 class="text-3xl md:text-4xl font-extrabold bg-linear-to-r from-cyan-400 to-blue-400 bg-clip-text text-transparent">
            Expense Tracker
          </h1>
        </div>
        <p class="text-gray-300 text-sm">Track your income & expenses easily</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
        <div class="bg-linear-to-br from-green-500/20 to-emerald-500/20 rounded-2xl p-5 border border-green-500/30">
          <p class="text-gray-300 text-sm font-semibold mb-2">💰 Income</p>
          <p class="text-2xl font-bold text-green-400">৳{{ totalIncome.toFixed(2) }}</p>
        </div>
        <div class="bg-linear-to-br from-red-500/20 to-rose-500/20 rounded-2xl p-5 border border-red-500/30">
          <p class="text-gray-300 text-sm font-semibold mb-2">💸 Expense</p>
          <p class="text-2xl font-bold text-red-400">৳{{ totalExpense.toFixed(2) }}</p>
        </div>
        <div class="bg-linear-to-br from-cyan-500/20 to-blue-500/20 rounded-2xl p-5 border border-cyan-500/30">
          <p class="text-gray-300 text-sm font-semibold mb-2">💵 Balance</p>
          <p :class="balance >= 0 ? 'text-cyan-400' : 'text-red-400'" class="text-2xl font-bold">৳{{ balance.toFixed(2) }}</p>
        </div>
      </div>

      <div class="bg-white/10 rounded-2xl p-6 border border-white/20 mb-6">
        <h2 class="text-lg font-bold text-white mb-4">➕ Add Transaction</h2>
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
          <input
            v-model="description"
            type="text"
            class="md:col-span-2 h-12 rounded-xl border border-white/30 bg-white/10 px-4 text-white placeholder-gray-400 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/30"
            placeholder="Description (e.g., Salary, Food)"
          />
          <input
            v-model.number="amount"
            type="number"
            step="0.01"
            class="h-12 rounded-xl border border-white/30 bg-white/10 px-4 text-white placeholder-gray-400 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/30"
            placeholder="Amount"
          />
          <select
            v-model="type"
            class="h-12 rounded-xl border border-white/30 bg-white/10 px-4 text-white focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/30"
          >
            <option value="income" class="bg-slate-800">💰 Income</option>
            <option value="expense" class="bg-slate-800">💸 Expense</option>
          </select>
        </div>
        <button
          @click="addTransaction"
          class="w-full mt-4 py-3 rounded-xl font-bold bg-linear-to-r from-cyan-500 to-blue-500 text-white hover:from-cyan-600 hover:to-blue-600 transition-all duration-200 active:scale-95"
        >
          ➕ Add Transaction
        </button>
      </div>

      <div class="bg-white/10 rounded-2xl p-6 border border-white/20">
        <div class="flex justify-between items-center mb-4">
          <h2 class="text-lg font-bold text-white">📋 Recent Transactions</h2>
          <button
            @click="clearAll"
            class="text-sm text-red-400 hover:text-red-300 transition-colors"
          >
            🗑️ Clear All
          </button>
        </div>
        
        <div v-if="transactions.length === 0" class="text-center py-8 text-gray-400">
          <p>No transactions yet. Add one above!</p>
        </div>
        
        <div v-else class="space-y-3 max-h-64 overflow-y-auto">
          <div
            v-for="(transaction, index) in transactions"
            :key="index"
            class="flex justify-between items-center bg-white/5 rounded-xl p-4 border border-white/10 hover:bg-white/10 transition-all"
          >
            <div class="flex items-center gap-3">
              <span class="text-2xl">{{ transaction.type === 'income' ? '💰' : '💸' }}</span>
              <div>
                <p class="text-white font-semibold">{{ transaction.description }}</p>
                <p class="text-gray-400 text-xs">{{ new Date(transaction.date).toLocaleDateString() }}</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <p :class="transaction.type === 'income' ? 'text-green-400' : 'text-red-400'" class="font-bold">
                {{ transaction.type === 'income' ? '+' : '-' }}৳{{ transaction.amount.toFixed(2) }}
              </p>
              <button
                @click="deleteTransaction(index)"
                class="text-gray-400 hover:text-red-400 transition-colors"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <div class="mt-8 pt-6 border-t border-white/20 text-center">
        <p class="text-xs uppercase tracking-widest text-gray-400 mb-2">Coded by</p>
        <a 
          href="https://github.com/fatintawsifhoque" 
          target="_blank" 
          class="text-xl font-bold bg-linear-to-r from-cyan-400 to-blue-400 bg-clip-text text-transparent hover:scale-110 transition-transform duration-300 inline-block cursor-pointer"
        >
          Fatin Tawsif Hoque
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const description = ref('');
const amount = ref('');
const type = ref('expense');
const transactions = ref([]);

const totalIncome = computed(() => {
  return transactions.value
    .filter(t => t.type === 'income')
    .reduce((sum, t) => sum + t.amount, 0);
});

const totalExpense = computed(() => {
  return transactions.value
    .filter(t => t.type === 'expense')
    .reduce((sum, t) => sum + t.amount, 0);
});

const balance = computed(() => {
  return totalIncome.value - totalExpense.value;
});

const addTransaction = () => {
  if (!description.value || !amount.value || amount.value <= 0) {
    alert('Please enter valid description and amount!');
    return;
  }

  transactions.value.unshift({
    description: description.value,
    amount: parseFloat(amount.value),
    type: type.value,
    date: new Date().toISOString()
  });

  description.value = '';
  amount.value = '';
};

const deleteTransaction = (index) => {
  transactions.value.splice(index, 1);
};

const clearAll = () => {
  if (confirm('Are you sure you want to clear all transactions?')) {
    transactions.value = [];
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap');

.font-poppins {
  font-family: 'Poppins', sans-serif;
}

::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
}

::-webkit-scrollbar-thumb {
  background: rgba(34, 211, 238, 0.5);
  border-radius: 10px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(34, 211, 238, 0.8);
}
</style>