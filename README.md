//+------------------------------------------------------------------+
#property strict

// INPUTS
input int Tenkan = 9;
input int Kijun  = 26;

input double LotSize = 0.01;
input int StopLoss = 300;   // puntos
input int TakeProfit = 600; // puntos

input ENUM_TIMEFRAMES HTF = PERIOD_H1;

//+------------------------------------------------------------------+

double GetTenkan(int shift, ENUM_TIMEFRAMES tf)
{
   double high = iHigh(NULL, tf, iHighest(NULL, tf, MODE_HIGH, Tenkan, shift));
   double low  = iLow(NULL, tf, iLowest(NULL, tf, MODE_LOW, Tenkan, shift));
   return (high + low) / 2.0;
}

double GetKijun(int shift, ENUM_TIMEFRAMES tf)
{
   double high = iHigh(NULL, tf, iHighest(NULL, tf, MODE_HIGH, Kijun, shift));
   double low  = iLow(NULL, tf, iLowest(NULL, tf, MODE_LOW, Kijun, shift));
   return (high + low) / 2.0;
}

//+------------------------------------------------------------------+

bool IsDoji(int shift)
{
   double body = MathAbs(Open[shift] - Close[shift]);
   double range = High[shift] - Low[shift];
   if(range == 0) return false;

   return (body <= range * 0.1);
}

//+------------------------------------------------------------------+

bool NearKijun(int shift)
{
   double kijun = GetKijun(shift, PERIOD_CURRENT);
   return MathAbs(Close[shift] - kijun) <= (High[shift] - Low[shift]);
}

//+------------------------------------------------------------------+

bool BuyCondition()
{
   double tenkanLTF = GetTenkan(0, PERIOD_CURRENT);
   double kijunLTF  = GetKijun(0, PERIOD_CURRENT);

   double tenkanHTF = GetTenkan(0, HTF);
   double kijunHTF  = GetKijun(0, HTF);

   return IsDoji(0) &&
          NearKijun(0) &&
          tenkanLTF > kijunLTF &&
          tenkanHTF > kijunHTF;
}

//+------------------------------------------------------------------+

bool SellCondition()
{
   double tenkanLTF = GetTenkan(0, PERIOD_CURRENT);
   double kijunLTF  = GetKijun(0, PERIOD_CURRENT);

   double tenkanHTF = GetTenkan(0, HTF);
   double kijunHTF  = GetKijun(0, HTF);

   return IsDoji(0) &&
          NearKijun(0) &&
          tenkanLTF < kijunLTF &&
          tenkanHTF < kijunHTF;
}

//+------------------------------------------------------------------+

void OpenBuy()
{
   OrderSend(Symbol(), OP_BUY, LotSize, Ask, 10,
             Ask - StopLoss * Point,
             Ask + TakeProfit * Point,
             "Onasis Buy", 0, 0, clrGreen);
}

void OpenSell()
{
   OrderSend(Symbol(), OP_SELL, LotSize, Bid, 10,
             Bid + StopLoss * Point,
             Bid - TakeProfit * Point,
             "Onasis Sell", 0, 0, clrRed);
}

//+------------------------------------------------------------------+

bool HasOpenOrder()
{
   for(int i=0; i<OrdersTotal(); i++)
   {
      if(OrderSelect(i, SELECT_BY_POS, MODE_TRADES))
      {
         if(OrderSymbol() == Symbol())
            return true;
      }
   }
   return false;
}

//+------------------------------------------------------------------+

void OnTick()
{
   if(HasOpenOrder()) return;

   if(BuyCondition())
      OpenBuy();

   if(SellCondition())
      OpenSell();
}
