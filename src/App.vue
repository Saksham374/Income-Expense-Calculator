
<template>
 <Header/>
 <div class="container">
    <Balance :total = "+total"/>
    <IncomeExpenses :income = "+income" :expenses = "+expenses"/>
    <TransactionList :transactions="transactions" @transactionDeleted="handleTransactionDeleted"/>
    <AddTransaction @transaction-submitted="handleTransactionSubmitted"/>
 </div>
</template>

<style scoped></style>
<script setup>
import Header from './component/Header.vue';
import Balance from './component/Balance.vue';
import IncomeExpenses from './component/IncomeExpenses.vue';
import TransactionList from './component/TransactionList.vue';
import AddTransaction from './component/AddTransaction.vue';
import { ref , computed ,onMounted } from 'vue'; 
import { useToast } from 'vue-toastification';

const toast = useToast();

const transactions= ref([] );

onMounted(() =>{
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));
 
  if(savedTransactions){
    transactions.value = savedTransactions;
  }

});


// Get total
const total = computed( () => {
     return transactions.value.reduce( (acc,transaction) => {
         return acc + transaction.amount;
     },0)
   });   

//Get income
const income = computed( ()=> {
      return transactions.value.filter((transaction)=> transaction.amount > 0)
      .reduce((acc,transaction) => {
        return acc + transaction.amount;
      },0).toFixed(2);
   });

//Get expenses
const expenses = computed( ()=> {
      return transactions.value.filter((transaction)=> transaction.amount < 0)
      .reduce((acc,transaction) => {
        return acc + transaction.amount;
      },0).toFixed(2);    
   });

const handleTransactionSubmitted = (transactionData) =>{
        transactions.value.push({
          id:generateUniqueId(),
          text:transactionData.text,
          amount: transactionData.amount
        });
        savedTransactionsToLocalStorage();
        toast.success('Transaction added')
   };

const generateUniqueId = () =>{
    return Math.floor(Math.random() * 1000000);

   }
   
const handleTransactionDeleted = (id) => {
     transactions.value = 
     transactions.value.filter(  (transaction)  => transaction.id !== id);
     savedTransactionsToLocalStorage();
     toast.success("Transaction deleted"); 
   };

const savedTransactionsToLocalStorage = () => {
  localStorage.setItem('transactions',JSON.stringify(transactions.value));
}   

</script>
